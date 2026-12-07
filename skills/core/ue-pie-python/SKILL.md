---
name: ue-pie-python
description: Use when driving a running PIE game from editor Python.
metadata:
  engine-version: "5.9"
  category: tooling
  aliases: "PIE, play in editor, playtest, running game, game world, live widget, UMG from Python, click button, press button, read text block, in-game screenshot, smoke test, automation test, execute_python PIE"
---

# Python against a running PIE game

Editor Python can reach into a running Play-In-Editor session: find the game world, read
game state, find the on-screen widgets, read their text, press their buttons, capture the
viewport and run automation tests. Almost every failure is a guessed name: the Python API
exposes only reflected, script-visible members, and the UMG/Slate internals people reach for
first (`widget_tree`, `GetWidgetFromName`, cached geometry, `SubsystemBlueprintLibrary`) are
not among them. In a 48-hour UE 5.9 game-jam project (2026-11) about 40 failed calls came
from exactly this, and agents wrote a PIE driver at least eight times. This skill is the set of
calls that worked, checked against the 5.9 source.

The Python mechanics (name mapping, property access, enums, the `execute_python` tool's
contract) are in `ue-editor-scripting-and-python`; Level Sequence playback and scrubbing in
PIE are in the Sequencer skills.

## When to use this skill

- An automated playtest or smoke run: start PIE, drive the game, assert on state, capture.
- Reading or pressing UI in the running game: menus, HUD text, text entry, buttons.
- Getting a game subsystem, the game mode, the player controller or actors from PIE.
- Screenshots of the running game (with UI) at fixed window sizes.
- Running the project's automation tests from a script.

## Mental model

1. **Two worlds.** The editor world (`get_editor_world()`) and the PIE world
   (`get_game_world()`, `None` when nothing runs). Everything game-side (game instance,
   subsystems, widgets, pawns) lives in the PIE world and dies when PIE stops; wrappers you
   kept become invalid. Fetch them again in every call.
2. **Only reflected API.** A C++ function is callable from Python only if it is a
   `UFUNCTION` that is `BlueprintCallable`/`BlueprintPure` (or `PythonCallable`) and not
   `BlueprintInternalUseOnly`; a property only if it is reflected, script-visible and not
   protected. Drive the game through its own `BlueprintCallable` functions (start with a
   seed, skip the intro) rather than poking internals. When something you need is not
   exposed, add a small `BlueprintCallable` in the game module.
3. **PIE blocks editing.** While PIE runs the editor refuses some edits
   (`CompileWidgetBlueprint: Not supported during PIE`, `Cannot get the current level while
   PIE is active`). Save and compile first; stop PIE, fix, start again.
4. **The game only advances while the editor ticks.** A script that blocks (a `time.sleep`
   in a helper module, a long synchronous loop) freezes PIE. To sample game state over time,
   await a tool that spans time (see "Sampling over time"), or split the samples across
   separate `execute_python` calls.
5. **Asset queries come back empty during PIE.** `EditorAssetLibrary.list_assets` returned
   nothing for a folder that existed while PIE ran; stop PIE before asset reads, or load by
   exact path.

## 1. Session: start, size, stop

The unkeyed `StartPIE`/`StopPIE` example assumes exclusive control of a disposable editor throughout the run. If a user or another tool can replace Play, verify request-specific ownership support before changing anything. Check the active request at each input, capture and stop, including nested dispatches after an `await`; the same PID, world lookup or `IsPIERunning` value can describe the replacement. If the driver cannot distinguish the requests, leave Play untouched.

```python
# before PIE: save YOUR edits by path, so nothing you will want to fix is pending.
# Never save_dirty_packages(True, True) here: it also persists packages other agents or the
# user left dirty (and triggers source-control checkouts for each). Look first.
ELS = unreal.EditorLoadingAndSavingUtils
dirty = [p.get_name() for p in list(ELS.get_dirty_map_packages()) + list(ELS.get_dirty_content_packages())]
mine = [p for p in dirty if p in MY_PACKAGES]           # MY_PACKAGES: paths this task edited
for p in mine:
    unreal.EditorAssetLibrary.save_asset(p, only_if_is_dirty=False)
others = sorted(set(dirty) - set(mine))                 # not yours: report, don't save or discard
level = unreal.get_editor_subsystem(unreal.UnrealEditorSubsystem).get_editor_world().get_path_name()

# window size: set BOTH settings objects (different objects; with one set the window
# reopens at the size it last closed at)
for ps in (unreal.get_editor_subsystem(unreal.LevelEditorSubsystem).get_play_settings(),
           unreal.LevelEditorPlaySettings.get_default_object()):
    ps.set_editor_property("new_window_width", 1280)
    ps.set_editor_property("new_window_height", 720)
    ps.set_editor_property("new_window_position", unreal.IntPoint(100, 100))

await call_tool("EditorToolset.EditorAppToolset.StartPIE",
                options={"playMode": "PlayMode_InEditorFloating", "warmupSeconds": 2})
ues = unreal.get_editor_subsystem(unreal.UnrealEditorSubsystem)
for _ in range(100):                                   # wait for a player controller
    world = ues.get_game_world()
    if world and unreal.GameplayStatics.get_player_controller(world, 0):
        break
    await asyncio.sleep(0.1)                           # the editor ticks during the await
```

- `StartPIE` (`EditorAppToolset.h`) takes an optional `FPIESessionOptions`: `bSimulate`,
  `PlayMode` (in-viewport by default; out-of-process modes are downgraded to in-viewport),
  `StartTransform`, `WarmupSeconds` (default 2). It errors if a session is active or queued and
  has a 30 s limit. A **floating window** (`PlayMode_InEditorFloating`) has a size you control
  and a title you can find (`"<Project> Preview [NetMode: ...]"`).
- Settle cleanup on failures as well as success. In the exclusive example, stop a confirmed running session and wait for its world to disappear. On a shared editor, use a request-specific stop that rechecks at the effect; a lost start reply or a world that already disappeared is not proof your call stopped anything.
- **A backgrounded editor runs PIE at a few frames per second, and a minimized one freezes it
  (world time stays 0).** Timed waits and sequences then go wrong. `t.IdleWhenNotInForeground`
  and `Slate.bAllowThrottling` did not control it in the jam, and
  `unreal.EditorPerformanceSettings` is not in the Python API: keep the editor in the
  foreground and restored while a run needs real time.
- **Console variables outlive PIE.** A cvar set during PIE stays set for the editor session;
  one left at 0 by a capture run made an unrelated automation test fail later. Put back every
  cvar you change. `unreal.SystemLibrary.execute_console_command(world, "DisableAllScreenMessages")`
  keeps shader-compile and lighting warnings out of captures.
- Keep each `execute_python` call under about 50 s; split a run into short phases with state
  in a helper module, or run it as a background task that writes JSON lines a later call
  reads.

## Sampling over time

Prove the game ticks during your wait before trusting samples: read
`GameplayStatics.get_time_seconds(world)` before and after one `await asyncio.sleep(0.2)`. If it
advances (it does with the editor window restored and background throttling off), an
`asyncio.sleep` loop samples real frames and montages, timers and physics run under it. If every
sample reads the same frame, await a tool that spans time instead: loop
`await call_tool('InputToolset.InputToolset.ApplyInput', Entries=..., DurationSeconds=0.12)`
and read state after each await.

- Before a timed run, turn editor background throttling off if the project exposes a switch for
  it (an editor plugin's performance service, an Editor Preferences setting) and restore the
  window without focusing it; put the setting back on exit. An unfocused editor then holds a
  normal frame rate, so the run does not need the foreground.
- Per-frame work (driving a deformer input, logging pose, feeding movement input) belongs in a
  tick callback, not in the awaiting loop: the loop wakes less often than the game ticks, so
  input added there is applied on some frames only. Give every field the callback reads a
  default before installing it, because it fires during setup, before your script reaches the
  line that assigns the field. Collect callback exceptions in a list and assert it empty after
  each wait; an exception raised inside a callback is otherwise lost.

- `ApplyInput` entries use lowercase keys: `{'action': {'refPath': '/Game/Input/IA_Move.IA_Move'},
  'value': {'x': 0, 'y': 1, 'z': 0}}` for an Enhanced Input action, `{'key': 'MouseWheelAxis',
  'value': {'x': 1, ...}}` for a raw key (proves the mapping context, not just the handler).
  `DurationSeconds=0` is a one-tick tap.
- For a neck-turn check, hold a real animation at several positions on the transient body, keeping the camera fixed. Verify head rotation relative to the upper spine changes and face/body head sockets coincide after each tick. Camera orbit alone does not test deformation. For MetaHumans, see [held range-of-motion poses](references/pie-toolsets.md#held-range-of-motion-poses).
- Measure animation in actor space, not world space: sample
  `pawn.get_actor_transform().inverse_transform_location(mesh.get_socket_location('foot_l'))`
  while moving; a value that never changes means that bone is not animating.

## 2. Finding things in the PIE world

```python
world = unreal.get_editor_subsystem(unreal.UnrealEditorSubsystem).get_game_world()
gi    = unreal.GameplayStatics.get_game_instance(world)
flow  = unreal.get_game_instance_subsystem(gi, unreal.MyFlowSubsystem)   # 5.9+
ws    = unreal.get_world_subsystem(world, unreal.MyWorldSubsystem)       # 5.9+
gm    = unreal.GameplayStatics.get_game_mode(world)
pc    = unreal.GameplayStatics.get_player_controller(world, 0)
doors = unreal.GameplayStatics.get_all_actors_of_class(world, unreal.MyDoor)
tagged = unreal.GameplayStatics.get_all_actors_with_tag(world, "Enemy")
```

- `USubsystemBlueprintLibrary` is not in Python (all `BlueprintInternalUseOnly`), and
  `gi.get_subsystem(...)`, `unreal.get_game_instance(...)`, `MySubsystem.get()` do not exist.
  The getter must match the subsystem kind, or it raises
  `Cannot nativize 'X' as 'Class' (allowed Class type: 'GameInstanceSubsystem')`.
- `get_local_player_subsystem(local_player, cls)` needs a `LocalPlayer`, and
  `APlayerController::GetLocalPlayer` is C++ only. Iterating
  `unreal.ObjectIterator(unreal.LocalPlayer)` and keeping the one whose outer is your game
  instance is one route (not run); a `BlueprintCallable` getter in the game is the reliable
  one.
- Never search worlds by name: stale `/Memory/UEDPIE_*` worlds linger after a session.
- **Check the possessed pawn before a character-specific capture.** Load the expected generated class with `cls = unreal.load_class(None, generated_class_path)` and compare `pawn.get_class() == cls` for an exact match: `cls` is an Unreal class handle, not a Python type for `isinstance`. If the map supplies a different pawn and spawn behavior is not under test, spawn the intended pawn transiently in server PIE, call `pc.possess(spawned)`, let PIE tick, then re-fetch `GameplayStatics.get_player_pawn(world, 0)` and assert its identity and required mesh. This tests the character without changing the map's GameMode.
- **Identify an unexplained object on screen** by listing every actor's primitive components
  within a few metres of the pawn (any class, not just `StaticMeshActor`), then read
  `get_actor_label()`, class, controller and `auto_possess_ai`. A `DefaultPawn` with
  `PLACED_IN_WORLD` and an AI controller is a leftover level placeholder, not the game mode's
  spawn; check the map before touching the game mode.
- Out-param functions return their outputs (`get_all_actors_of_class` returns the list).

## 3. Live widgets

```python
cls = unreal.load_class(None, "/Game/UI/WBP_Title.WBP_Title_C")          # the generated class
found = unreal.WidgetLibrary.get_all_widgets_of_class(world, cls, False)  # False: not top-level only
shown = [w for w in found if w.is_in_viewport() or w.get_parent()]
title = shown[-1] if shown else None
```

- The Python name is `unreal.WidgetLibrary` (`UWidgetBlueprintLibrary` has
  `ScriptName="WidgetLibrary"`); `unreal.WidgetBlueprintLibrary` does not exist. Likewise
  `unreal.SlateLibrary`, not `SlateBlueprintLibrary`.
- **Removed screens linger** until garbage collection and still react to presses. Take a
  widget that is in the viewport or has a parent, the last one when several qualify.
- **Child widgets.** A widget that is a Blueprint variable reads with
  `title.get_editor_property("Btn_Start")`. For the rest (not a variable, created by C++ at run
  time, or a C++ `BindWidget` member that is protected: `is protected and cannot be read`),
  iterate objects and match the path; a child's path is `<widget path>.WidgetTree.<Name>`:

  ```python
  def child(widget, name):
      try:
          c = widget.get_editor_property(name)
          if c: return c
      except Exception:
          pass
      prefix = widget.get_path_name() + ".WidgetTree."
      for w in unreal.ObjectIterator(unreal.Widget):
          if w.get_path_name() == prefix + name:
              return w
      return None
  ```
- **These fail; do not try them:** `widget.widget_tree` / `get_editor_property("widget_tree")`
  (`UUserWidget::WidgetTree` has no script-visible specifier), `widget.get_widget_from_name(...)`
  (`GetWidgetFromName` is not a `UFUNCTION`), `unreal.WidgetBlueprintLibrary`. On the
  **asset** side, `WidgetBlueprint` has no Python `widget_tree` or `parent_class` either; a
  design-time widget can be loaded by path:
  `unreal.load_object(None, "/Game/UI/WBP_X.WBP_X:WidgetTree.<Name>")` (not run in the jam).
- **Text:** `str(text_block.get_text())`; `Text + str` is a `TypeError`. A text entry:
  `entry.set_text("110")`.
- **Geometry reads zero from Python.** `widget.get_cached_geometry()` through
  `unreal.SlateLibrary.local_to_absolute` / `get_absolute_size`, and
  `unreal.WidgetLayoutLibrary.get_viewport_widget_geometry(world)`, returned all zeros on two
  days of the jam while the same geometry was real in C++. Take positions from a SlateInspector
  snapshot (section 4). `unreal.WidgetLayoutLibrary.get_viewport_size(world)` did return the
  viewport size.

## 4. Pressing, clicking, typing

Order of preference: press through the game's own flow to move the game along; prove each
interactive screen once with a real Slate click; keys and Enhanced Input actions through the
engine's input toolset.

- **`button.on_clicked.broadcast()` is not a click.** It runs the bound handlers and skips hit
  testing, focus and visibility, so it "clicks" a covered button or one on a removed screen.
  Use it to drive flow; do not take it as proof the player can click.
- **A real click** goes through the engine's 5.9 toolsets (`WidgetFinder` plugin and
  `SlateInspectorToolset`). As it ran in the jam:
  `WidgetFinder.WidgetFinderSubsystem.StartService` → `GetQuerySyntax` (read the grammar once)
  → `Query` with `request={"query": "text(*HOW TO PLAY*)"}` (the argument is `request`, not
  `query`) → take `results[0].ref` → `SlateInspectorToolset.SlateInspectorToolset.Click` with
  `ref=<ref>` → `True`, and the page opened. Text matches exactly unless it globs:
  `text(HOW TO PLAY)` found nothing, `text(*HOW TO PLAY*)` found the label, and clicking the
  label's ref pressed its button. `True` means delivered, not handled: confirm with a capture
  or a state read; on `False` read `LastRefusal`. `StopService` when done.
- **Refs and positions without WidgetFinder:** `Windows(action="list")` returns JSON with each
  window's `ref` and `title` (the PIE window's title contains `Preview`); `Snapshot(ref=<window
  ref>, maxDepth=60)` returns one widget per line with `[ref=...]` and `[pos=x,y size=w,h]` in
  desktop pixels. Collapsed and hidden widgets are left out: a missing line means not visible.
  `PressKey(key="Escape")`, `Type(ref, text, submit)`, `Hover`, `Drag(startRef, endRef)`,
  `ReleaseHeldInput` (after an interrupted `MouseDown`/`KeyDown`) are on the same toolset.
- **Resize a running window:** `Windows(action="resize", ref=<ref>, width=..., height=...)`
  sets the outer size (client plus frame); read the result back with
  `unreal.WidgetLayoutLibrary.get_viewport_size(world)`.
- The editor serves Epic's own guidance for this as in-engine skills (`debug_runtime_ui_bug`
  in `EditorToolset`, `input_simulation` in `SlateInspectorToolset`); list them with
  `ToolsetRegistry.AgentSkillToolset.ListSkills`.

Toolset and parameter details: [references/pie-toolsets.md](references/pie-toolsets.md).

## 5. Writing to live objects and spawning

- **Call setters, not `set_editor_property`, on live game objects.** On a component of a
  Blueprint actor a notified property change re-runs the construction script and replaces the
  components. Anything that cached the old components (LOD Sync's part list, anim links) silently
  stops working, so later readings and A/B tests in the same session are garbage. That includes
  the spring arm length and LOD Sync's own mapping. Change state the way the player does (the
  zoom action through `ApplyInput`) or through a setter function; if you must write a property,
  pass `unreal.PropertyAccessChangeNotifyMode.NEVER` as the third argument. When a readout turns
  empty or stops changing mid-run, suspect your own earlier write before the game, and step
  through your setup with a read after each step to find which one did it. This applies to a
  component you added yourself with `AddComponentByClass` too: assign a `BlueprintReadWrite`
  property as a plain attribute (`comp.region = asset`), which sends no change notification.
  The symptom is a stale wrapper, not an error: the old component's `skeletal_mesh_asset`
  reads `None` and whatever your component attached is gone.
- **Deferred spawning is not exposed:** `GameplayStatics.BeginDeferredActorSpawnFromClass` /
  `FinishSpawningActor` are `BlueprintInternalUseOnly`. `EditorActorSubsystem.spawn_actor_*`
  places into the editor world, not the PIE world. To spawn into PIE, call a game-side
  `BlueprintCallable` that spawns (it can do the deferred spawn in C++), or have the game
  spawns it (or an editor plugin's PIE spawn service, if the project has one). A debug camera
  you spawn this way: set it as the view target with
  `pc.set_view_target_with_blend(cam, 0.0)`; a light you move must be Movable.
- **Re-find a spawned actor by something only it has** (spawn location, a tag you set), not
  `get_all_actors_of_class(...)[0]`: level actors of the same class come first.
- **Move an unpossessed copy** (jog, stop, jump on a disposable character while the player keeps
  possession): set `character_movement.run_physics_with_no_controller` to `True` with
  `PropertyAccessChangeNotifyMode.NEVER`, enable collision, `set_movement_mode(MOVE_WALKING)`,
  then call `add_movement_input(direction, 1.0, True)` every tick and `jump()` /
  `stop_jumping()`. Assert the gates from logged velocity (jog speed reached, speed back to
  zero, upward velocity, grounded at the end), and teleport the copy home with
  `stop_movement_immediately()` between passes so each pass crosses the same ground and light.
- **Side-by-side comparison:** spawn the source asset (e.g. the original character Blueprint)
  next to the player's version under the same light and camera to tell whether a visual fault
  comes from the source or from your game-side setup.

## 6. Captures

- `SceneCaptureToolset.SceneCaptureToolset.CaptureGameViewport(World, MaxResolution)` captures
  the PIE viewport as Slate draws it, UMG included. In a script pass the world object
  (`world=world, maxResolution=1280`); over MCP pass `{"refPath": ...}` of a world from
  `ListWorlds`. A wrong or empty world gives `the given world is not a live Editor, PIE, or
  Game world`. `maxResolution` caps the **longest** edge and defaults to 1024: pass the window
  width for a 1:1 image.
- In a script the result carries the PNG as base64 under `image` → `data`: decode it to a file
  and return the path, never the base64.
- **Fixed-angle character close-ups to files** (for before/after looks at a mesh change):
  zoom the gameplay camera in through its own input action, freeze the scene with
  `unreal.GameplayStatics.set_global_time_dilation(world, 0.0001)` and confirm
  `GameplayStatics.get_time_seconds(world)` stops advancing between shots (a `slomo` sent
  through `PIEActorService.console_command` left game time running, so the idle moved the head
  and its cast shadow between "identical" frames). Before comparing variants, take two shots
  with no change and diff them (`numpy` mean absolute difference under ~1/255 on the region of
  interest); a paired comparison without that check can show lighting "changes" that are just
  animation. Then per view `pc.set_control_rotation(unreal.Rotator(pitch=p, yaw=pawn_yaw + dy, roll=0))`, await
  a short `ApplyInput` so the camera updates, and
  `unreal.AutomationLibrary.take_high_res_screenshot(1600, 900, path)`. Front is `dy` 180 with
  a small positive pitch, side about 100, back about 20. Capture the unchanged and the changed
  mesh in the same session from the same list of views, and crop the same box from each.
- `set_skeletal_mesh_asset` on a live component resets its materials to the new mesh's
  defaults: record `get_material_slot_names()` and `get_material(i)` first and re-apply by slot
  name with `get_material_index(name)` / `set_material(i, m)`, or the swap is judged in the
  wrong skin.
- **Material A/B in PIE.** Runtime materials on a live component are often already
  `MaterialInstanceDynamic`s: read them with `mi.get_scalar_parameter_value(name)` and write the
  MID directly (the editor-only `MaterialEditingLibrary.get_material_instance_*` getters reject
  MIDs). Prefer the material's own scalar controls over swapping textures. To preview a texture in a
  virtual-texture slot (`... VT` parameters), import it with `virtual_texture_streaming=True`:
  a plain texture there renders garbage (black skin). Load the original the same way as the
  candidate and compare those two, because the import path alone changes the look. To split geometry from
  shading, set every slot to `/Engine/BasicShapes/BasicShapeMaterial`: what survives is mesh.
- Validate posed mesh parity with the compared LOD actively rendered on both players. A read of an inactive tier may contain differently posed vertices outside the corrective patch; compare those indices separately before attributing a visible regression.
- To test corrective continuity, sweep the actual camera input to both stops, log rendered LODs in each direction, and transfer only to tiers reached. Project displacement onto each tier’s own skin triangles rather than reusing vertex IDs; verify off/on/restored geometry and compare zoom recordings with the correction disabled and enabled.
- Test a corrective morph at the actual gameplay zoom with LOD Sync untouched. Read the rendered face LOD from sync debug text, compare posed vertices off/on/restored on that specific LOD, and use LOD0 as a positive control. Full runtime weight can produce zero displacement on a lower LOD.
- When widening a corrective morph, measure each edge in its transition against itself, not just the worst bend across the patch: a formerly flat edge can sharpen while the overall score improves. Locate the largest regression in the actual camera view before calling it a new visible fold. If it reaches the silhouette, project the actual posed edge midpoint into clean stills at both turns; a marker attached to a nearby bone can drift, and compression blocks in a moving recording can resemble a crease. Toggle off/on/repeat/off on one scratch mesh in the held gameplay pose; then exercise the driver through both turns and return.
- Verify the first skin frame actually shows skin: a live MID readback can precede a warm shader in the rendered frame. Take a warmed repeat and a restored control; identify head MIDs by material instance and slot readback, not a presumed `skin` slot name.
- Check the rendered orientation against the requested camera, even on a warm repeat. If a high-resolution shot shows the previous view, discard that pairing and capture the settled live framebuffer with `CaptureGameViewport`.
- A viewport recording's MP4 carries coloured single-pixel speckle on high-contrast edges at every `maxResolution`; judge fine surface detail from lossless `CaptureGameViewport` stills of the same held poses, and use the recording for motion.
- `execute_python` rejects any import below the top of the script: to load a module from a folder you add to `sys.path` in the same call, use `importlib.import_module(name)`; fetch it in later calls from `sys.modules` so its state survives (a reload resets module globals).
- Settle before capturing: about 0.3-0.4 s after a UI change, about 1 s after a camera cut or a
  sequence scrub (temporal AA, texture streaming). Look at every capture you report.

- **Borrow the game viewport without touching possession:** record controller, controlled pawn,
  view target, camera location/rotation/FOV and the dirty-package list on entry; spawn your own
  camera actor and `set_view_target_with_blend(cam, 0.0)`; in `finally` set the entry view target
  back, destroy what you spawned, then re-read all of it and compare with the entry record (actor
  inventory and your callback registry included). Run that comparison after every take, failed
  ones too, and report it rather than assuming the restore worked.
- **Before / candidate / reverted in one recording.** Run the three passes on ONE disposable
  actor inside a single uncut recording, toggling only the change between passes (attach, then
  unset): one actor removes any actor-to-actor difference, and the third pass proves the fault
  returns. Take one control still first and compare it with the reference frame (hair, clothing,
  framing, light) before filming the set. For the side-by-side, log world time at each pass's
  playback start and cut the three panels from the one file at those offsets; check clip
  position agrees across passes at a few fixed offsets before calling them synchronized.
- **Measure a deformer in motion from one GPU dump:** the kernel's input buffer is the skinned
  surface without the change and its output is the surface with it, both from the same rendered
  frame. Score both (and their difference on the border vertices) for a before/after that needs
  no second actor and no pose matching. Restore every `r.DumpGPU.*` cvar afterwards. Count the
  kernel passes in each dump instead of asserting one: a frame that recreates the component's
  render state runs the deformer twice, and a CPU-skin readback (GeometryScript
  `copy_mesh_from_component`) causes exactly that, so wait about 0.2 s between the readback and
  the dump.
- **Check that a per-frame C++ driver is not a frame behind:** in a world-timer callback (it
  fires after the tick groups of the same frame) run the reference evaluator on the live pose
  and read the driver's output for that frame, while a clip plays at full speed. Equal values
  while the result moves millimetres per frame prove same-frame evaluation. Pick the measure
  before the run: one that already changes with pose cannot reveal a one-frame lag.
- **Review every clip on the real pawn:** play each `AnimSequence` with `play_slot_animation_as_dynamic_montage` on the body's own anim instance, one viewport recording per clip (the file is the clip, nothing to cut), then hold each clip at fixed positions for readbacks. A slot montage on an AnimBP that lacks that slot returns a montage and changes nothing: confirm with a bone or curve read before trusting it. On a MetaHuman, curves flow body -> face: the face's post-process copies pose and curves from the attached body. Prove it by playing a curve-only facial clip on the body alone and reading the face's curves. So play facial clips on the body's graph (expressions reach the face, the body's head IK turns the head, no seam); a clip played on the Face component turns only the face's head from its `Head*` curves and opens the neck seam. Do not forward the face's curves back to the body: they already include the body's and latch. If the face must not turn its own head, switch its head-movement variable off on the post-process instance after every anim init (an init recreates the instance with class defaults) and read the variable's exact name first: Epic spells it differently on the face and body AnimBPs, and a wrong name fails silently. Log the distance between the face and body `head` sockets each sample. Clips with root motion move the pawn; the game camera follows.
- **Time code without a viewport recording running.** A recording inflated a component's self-timed tick about four times; take timings in a separate pass with no recording, readback or background job, one sample per frame (sample when world time changes), and report median, p95 and max per scenario.
- **A deformer graph built for one LOD passes other LODs through unchanged.** Force each lower
  LOD with the change attached, read the rendered LOD per component, and capture a still at the
  fault pose: a correction that is perfect at LOD0 can still pop back to the fault at distance.
- For a moving A/B, start and stop a `SceneCaptureToolset` viewport recording around actual playback. Log clip position, pose, and applied correction each Slate tick. Stop on a verified clip position past the release, using bounded ticking waits; wall-clock duration and zero dropped frames do not prove playback reached it. Unregister the callback and stop the recording in `finally`. Check the finalized MP4's achieved frame rate: if fast reversals are undersampled, slow the clip and restore its original playback speed in the comparison video.

## 7. Logs and assertions

- `ConsoleToolset.LogsToolset.GetLogEntries(logCategory, pattern, maxEntries, logFilePath,
  maxCharsPerEntry)` returns recent log lines. Nothing scopes it to your run: write a marker
  first (`unreal.log("RUN 7f3 start")`) and judge only what follows. `print` lands under
  `LogPython`.
- A step is an assertion only if it compares: return expected and actual. Input + wait +
  screenshot proves nothing by itself; the game's own log lines are good evidence that an
  input arrived.

## 8. Automation tests

Toolset `AutomationTestToolset.AutomationTestToolset` (a bare `AutomationTestToolset` gives
`ToolsetIsNotRegistered`):

1. `DiscoverTests(bForceRediscover=False)` once per editor session (seconds).
2. `ListTests(nameFilter, tagFilter, limit)` → `{tests, total, returned}`; `limit` defaults to
   200, 0 = all. The parameter is `nameFilter`; `filter` is rejected.
3. `RunTests(testNames=[...])` (`No test names provided` = an empty list, usually the wrong
   field of `ListTests`), or `RunTestsByFilter(filterExpression)` with `"StartsWith:MyGame."`,
   `"^MyGame."`, `"Suffix$"`, a bare substring or `"Group:Smoke"`, joined with `+`.
4. The summary has `passed`, `failed`, `skipped`, `total`, `duration`, `tests`; each test has
   `name`, `state` (`"Success"` when it passed), `duration`, `errors`, `warnings`. There is no
   `results` or `returnValue` key inside a script.
5. A run longer than one call: poll `GetTestStatus`, read `GetTestResults`; `StopTests` cancels.

Editor session state leaks into tests (a cvar left behind, assets already loaded): confirm a new
failure in a fresh editor before calling it a regression.

## 9. Full-playthrough smoke runs

- **Fresh PIE world per case**: a reused world carries widgets, timers and subsystem state.
- **Fixed seed, ground truth logged first**, so a failure replays.
- **A win path and a fail path**, asserting the end state and that the ending really played.
- **Bounded waits that record their outcome** (wait for a state with a budget, log a timeout),
  never fixed sleeps.
- Drive most steps through the game's flow API and one case through the real UI. Logic belongs
  in automation tests; the PIE run covers what they cannot: sequences, cameras, UI and audio
  really playing.

## Error → cure

| Error | Cure |
|---|---|
| `module 'unreal' has no attribute 'SubsystemBlueprintLibrary'`, `'GameInstance' object has no attribute 'get_subsystem'` | `unreal.get_game_instance_subsystem(gi, cls)`, `get_world_subsystem(world, cls)` (5.9) |
| `Failed to find property 'widget_tree'`, `has no attribute 'get_widget_from_name'` | `get_editor_property("<VarName>")` or `ObjectIterator(unreal.Widget)` path match (section 3) |
| `module 'unreal' has no attribute 'WidgetBlueprintLibrary'` | `unreal.WidgetLibrary` |
| `Property ... is protected and cannot be read` | The `BindWidget` member is protected: find the child by path, or add a getter |
| `unsupported operand type(s) for +: 'Text' and 'str'` | `str(text)` |
| `CompileWidgetBlueprint: Not supported during PIE`, `Cannot get the current level while PIE is active` | Stop PIE first, or read the level before starting / use the PIE world's path |
| `the given world is not a live Editor, PIE, or Game world` | Pass the PIE world object (or its `refPath` from `ListWorlds`) |
| `was called with unrecognized parameter(s) [filter]` (ListTests) | `nameFilter` |
| `No test names provided` | `testNames` was empty |
| `ToolsetIsNotRegistered` | Use the namespaced name, `<Module>.<Class>` |
| World time stays 0, PIE at a few fps | Editor minimized, or in the background with throttling on: restore the window, turn background throttling off |
| `MaxResolution must be greater than zero` (StartViewportRecording) | Pass the viewport's longest edge; there is no "native" 0 |
| `'NoneType' object has no attribute ...` | `get_game_world()` / a lookup returned `None` (PIE not running, wrong class path) |

## Unverified (read in 5.9 source, not run in the jam)

- `unreal.get_local_player_subsystem(local_player, cls)`, and reaching a `LocalPlayer` through
  `ObjectIterator`.
- SlateInspectorToolset `Drag`, `Type`, `HitTest`, `WaitFor` (checks once: poll it),
  `Observe`/`Unobserve`, `Focus`, `Scroll`, `MouseDown`/`MouseMove`/`MouseUp`,
  `ReleaseHeldInput`, `GetUMGInfo`; `Click` ran over MCP only, never inside a script.
- WidgetFinder `WaitForQuery` and `Highlight`.
- `unreal.load_object(None, "/Game/UI/W_X.W_X:WidgetTree.<Name>")` for a design-time widget.

## References & source material

Engine source (UE 5.9):
- `Engine/Source/Editor/UnrealEd/Public/Subsystems/UnrealEditorSubsystem.h` — `GetEditorWorld`,
  `GetGameWorld`.
- `Engine/Source/Editor/LevelEditor/Public/LevelEditorSubsystem.h` — `GetPlaySettings`.
- `Engine/Source/Editor/UnrealEd/Classes/Settings/LevelEditorPlaySettings.h` — `NewWindowWidth`,
  `NewWindowHeight`, `NewWindowPosition`.
- `Engine/Source/Runtime/Engine/Classes/Kismet/GameplayStatics.h` — `GetGameInstance`,
  `GetPlayerController`, `GetGameMode`, `GetAllActorsOfClass`, `GetAllActorsWithTag`;
  `BeginDeferredActorSpawnFromClass` / `FinishSpawningActor` (`BlueprintInternalUseOnly`).
- `Engine/Source/Runtime/Engine/Public/Subsystems/SubsystemBlueprintLibrary.h` — Blueprint-only
  subsystem getters.
- `Engine/Plugins/Experimental/PythonScriptPlugin/Source/PythonScriptPlugin/Private/PyEngine.cpp`
  — `get_world_subsystem`, `get_game_instance_subsystem`, `get_local_player_subsystem`.
- `Engine/Source/Runtime/UMG/Public/Blueprint/WidgetBlueprintLibrary.h` — `ScriptName="WidgetLibrary"`,
  `GetAllWidgetsOfClass`.
- `Engine/Source/Runtime/UMG/Public/Blueprint/WidgetLayoutLibrary.h` — `GetViewportSize`,
  `GetViewportWidgetGeometry`.
- `Engine/Source/Runtime/UMG/Public/Blueprint/SlateBlueprintLibrary.h` — `ScriptName="SlateLibrary"`.
- `Engine/Source/Runtime/UMG/Public/Blueprint/UserWidget.h` — `WidgetTree` (no script
  specifier), `GetWidgetFromName` (not a `UFUNCTION`).
- `Engine/Plugins/Experimental/Toolsets/EditorToolset/Source/EditorToolset/Private/EditorAppToolset.h`
  — `FPIESessionOptions`, `StartPIE`, `StopPIE`, `IsPIERunning`.
- `Engine/Plugins/Experimental/Toolsets/EditorToolset/Source/EditorToolset/Private/LevelToolset.cpp`
  — `Cannot get the current level while PIE is active`.
- `Engine/Plugins/Experimental/Toolsets/SlateInspectorToolset/Source/SlateInspectorToolset/Public/SlateInspectorToolset.h`
  — `Windows`, `Snapshot`, `Click`, `LastRefusal`, `PressKey`, `Type`, `Drag`, `ReleaseHeldInput`.
- `Engine/Plugins/Experimental/WidgetFinder/Source/WidgetFinder/Public/WFSubsystem.h` —
  `StartService`, `GetQuerySyntax`, `Query(Request)`, `StopService`.
- `Engine/Plugins/Experimental/Toolsets/SceneCaptureToolset/Source/SceneCaptureToolset/Internal/SceneCaptureToolset.h`
  — `CaptureGameViewport(World, MaxResolution = 1024)`.
- `Engine/Plugins/Experimental/Toolsets/AutomationTestToolset/Source/AutomationTestToolset/Public/AutomationTestToolset.h`
  — `DiscoverTests`, `ListTests`, `RunTests`, `RunTestsByFilter`, `GetTestResults`,
  `GetTestStatus`, `StopTests`, result structs.
- `Engine/Plugins/Experimental/Toolsets/ConsoleToolset/Source/ConsoleToolset/Private/LogsToolset.h`
  — `GetLogEntries`.

Deep-dive references in this skill:
- [references/pie-toolsets.md](references/pie-toolsets.md) — tool names, parameters and result
  fields for PIE control, Slate input, WidgetFinder, captures, logs and automation tests, plus a
  minimal driver skeleton.

Related skills: `ue-editor-scripting-and-python` (Python mapping, `execute_python` contract),
`ue-umg-and-slate`, `ue-automation-and-testing`, `ue-subsystems`.
