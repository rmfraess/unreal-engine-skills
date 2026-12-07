# Lore + Git on one Unreal project (single-owner split)

Lore (Epic's open source VCS, pre-1.0) versions the binary Unreal content; Git versions everything
else (C++, Config, `.uproject`, scripts, docs, plugin submodules including `Plugins/*/Content`).
Every file has exactly one owner. Neither tool's ignore file may let a file into both.

## Find the install before anything else

- `lore` is often not on PATH. Find the running server first:
  `netstat -ano | grep -E ':4133[79]'`, then the PID's `ExecutablePath` and `CommandLine` via
  `Get-CimInstance Win32_Process -Filter 'ProcessId=<pid>'`. `lore.exe` sits next to `loreserver.exe`
  (this user: `H:\Lore\bin\v<ver>\`, server config `H:\Lore\server\config\local.toml`). Use the CLI
  from the same version folder as the running server.
- Health: `curl.exe -i http://127.0.0.1:41339/health_check` returns 200. QUIC/gRPC is port 41337.
- `lore-desktop` (Electron GUI) is not the CLI.
- Docs: https://epicgames.github.io/lore/ (quickstart, CLI reference). Pass `-P` (no pager) in
  agent shells.

## Reuse the user's existing rules

- `lore -P repository list lore://127.0.0.1:41337` lists repos; `repository info <url>` shows
  description and creator.
- To read one file from an existing repo without checking it out: `lore clone <url> <scratch> --bare`,
  then in it `lore reset .loreignore` (materializes that file), `lore history 20`, `lore branch list`.
  Take the `.loreignore` from there instead of writing one from scratch.
- Never reuse another project's repo for a new project: create a new one (`<Name>-v2` if the name is
  taken) and leave the old history alone.

## Set up

1. `.loreignore` (gitignore-style, ignore by default): `*`, then `!/.loreignore`, `!/Content/`,
   `/Content/**/*`, `!/Content/**/`, `!/Content/**/*.uasset`, `!/Content/**/*.umap`, re-ignore
   `/Content/**/*.uasset/` and `/Content/**/*.umap/` (a suffix exception also matches directories),
   then explicitly ignore `/.git/ /.lore/ /Binaries/ /Intermediate/ /Saved/ /DerivedDataCache/
   /Plugins/ /Source/ /Config/` and `.git` (a submodule's `.git` is a file, so no trailing slash).
2. `.gitignore` gets the exact complement: `/Content/**/*.uasset`, `/Content/**/*.umap`, `.lore/`.
   No Git LFS rules for content Lore owns.
3. In the project root: `lore -P repository create lore://127.0.0.1:41337/<Name> --description "..."
   --identity <user>`. It writes `.lore/config.toml` there.
4. Probe the split before the first commit: create `Content/__probe.uasset`, `Content/__probe.txt`
   and `Source/__probe.uasset`. `lore -P status --scan` must list only the Content `.uasset`;
   `git status --short --ignored` must show it as `!!` (ignored). Delete the probes.
5. `lore stage .loreignore`, `lore commit "<msg>"`, `lore push`; `lore status` must say in sync.
   Then `git add -A` and commit the Git side; check `.lore/` and no `.uasset` appear in `git status`.

## Pitfalls

- An empty `Content/` folder tree shows as added directories in `lore status`; stage only
  `.loreignore` for the first commit.
- The local server config may use `trust_unsigned_identity = true` (any local process can claim any
  identity): fine on a single-user workstation only; say so if the server is ever shared.
- Lore locking informs but does not block; coordinate edits of the same `.uasset` anyway.
