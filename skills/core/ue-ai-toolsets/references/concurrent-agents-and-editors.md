# Several agents, or several editors, at once

Everything here was read in the 5.9 source or measured on a running editor. Nothing below has been exercised
with two live agents: treat the flags as leads to smoke-test, not as a proven setup.

## Answer in this order

1. **Measure the machine before proposing anything that starts a process.** GPU memory is usually the limit, not
   RAM, and a recommendation the hardware cannot run wastes a round.
   ```powershell
   $p = (Get-Process UnrealEditor).Id
   (Get-Counter '\GPU Process Memory(*)\Dedicated Usage').CounterSamples |
     ? InstanceName -match "pid_${p}_" | % { $_.InstanceName; [math]::Round($_.CookedValue/1GB,2) }
   (Get-Counter '\GPU Adapter Memory(*)\Dedicated Usage').CounterSamples   # total in use per adapter
   Get-ItemProperty 'HKLM:\SYSTEM\ControlSet001\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0*' |
     % { $_.DriverDesc; $_.'HardwareInformation.qwMemorySize'/1GB }       # real card size
   ```
   `Win32_VideoController.AdapterRAM` is a 32-bit field and reports 4 GB for any larger card: read
   `qwMemorySize` instead. Stale adapters from earlier hardware can still be listed in that registry key.
2. **Ask which jobs must overlap.** The split that works depends on whether both need the same level, the
   viewport or Play mode. Two jobs on one single-file level cannot overlap under any scheme.
3. **Then choose a mechanism** from the sections below, and say which parts are unexercised.

## What one editor's MCP server does with several clients

- The server keeps a list of sessions, so several MCP clients can be connected at once.
- Every tool call runs on the game thread (`check(IsInGameThread())` throughout `ModelContextProtocolServer.cpp`).
  Single calls from different clients are therefore already serialized. **A queue or proxy in front of the
  server adds nothing at call level.**
- What is shared is the state between calls: the open level, the viewport camera, the selection, the undo
  buffer, the one Play session, and the set of dirty packages. A task is many calls, so the thing to protect is
  the **task**. That needs ownership (a lease naming who holds the world, plus per-agent package claims), not
  call ordering.
- `execute_python`: each call gets a fresh namespace. A synchronous script is wrapped in one undo transaction.
  A script with a top-level `await` is not, and it gives up the game thread at each await, so another client's
  call can run in the middle of it. Do not treat an awaiting script as atomic.
- While a modal dialog or slow task is up, the server refuses tool calls for every client.

### Rules for an agent that does not own the world

- Never load a level, start or stop Play, or move the viewport camera.
- Never call a save-everything function (`save_dirty_packages`): it persists the other agent's half-finished
  edits. Save your own packages by path.
- Touch only packages you have claimed.

### Looking at things without the shared viewport

`SceneCaptureToolset.Capture(World, Camera, Mode, Options)` renders offscreen from a camera the caller supplies
(a `ListViews` snapshot or a hand-built view), independent of where the viewport is looking.
`CaptureEditorViewport` takes a `ViewportId` from `ListEditorViewports`. Both are `Read` tools. Use these so
screenshots stop being a reason to hold the viewport.

## A second editor process on the same project

| Flag | Effect | Source |
|---|---|---|
| `-ModelContextProtocolPort=N` | Own MCP listener; without it the second editor loses the port and runs with no MCP | `ModelContextProtocolSettings.cpp` |
| `-ZenDataPath=<dir>` `-abslog=<file>` | Two processes on one project share `Saved/` and its Zen data; without these they corrupt each other's state | `Engine/Extras/AgentTools/Skills/unreal-headless-run/SKILL.md` |
| `-nullrhi` | No GPU device, so no VRAM; nothing can be rendered (no captures, no visual check) | same |
| `-AgentMode` | Unattended, offscreen unless `-nullrhi`, dialogs answered with their default | same |
| `-graphicsadapter=N` | Picks the adapter, e.g. an integrated GPU that draws on system RAM | `WindowsD3D.cpp`; cvar `r.GraphicsAdapter` in `RHI.cpp` |

- Each process holds its own in-memory copy of a package; whichever saves last wins. Split work by package,
  never by time.
- A build that relinks the editor module needs every editor on that checkout closed, and only one
  UnrealBuildTool runs per engine tree (`Engine/Extras/AgentTools/ProjectTemplate/AGENTS.md`).
- `Engine/Extras/AgentTools/ue_instances.py list|connect` reads `%LOCALAPPDATA%/UnrealEngine/Instances` to find
  running instances and their MCP ports. An empty list is not proof that no editor is running: confirm with the
  process list. `Engine/Extras/AgentTools/mcp/mcp_smoke.py wait|live --port N` is a stdlib client for checking
  that an editor's MCP answers.

## What decides whether level work can be split

- Check for `Content/__ExternalActors__`. Absent means the map is one `.umap`, so the whole level is a single
  lock unit and a single unmergeable file.
- The engine ships `ConvertLevelsToExternalActors` and `WorldPartitionConvertCommandlet`, which move actors to
  one file each. That is a conversion of the map: it needs authorization and a recovery point first.

## Multi-User Editing (unexercised lead)

`Engine/Plugins/Developer/Concert` plus `Engine/Binaries/Win64/UnrealMultiUserServer.exe`. Client flags read
in source: `-CONCERTAUTOCONNECT`, `-CONCERTISHEADLESS`, `-CONCERTDISPLAYNAME=`. Python-reachable through
`MultiUserClientStatics`: `ConfigureMultiUserClient`, `StartMultiUserDefaultConnection`,
`GatherSessionChanges`, `PersistSpecifiedPackages`. Resource locking exists
(`IConcertClientWorkspace::LockResources`) but only in C++. Not tried with MCP agents or a `-nullrhi` client.
