# Elden Ring — FPS Patch + Position-Trigger Auto FPS Lock

A [Cheat Engine](https://cheatengine.org/) table for **Elden Ring** speedruns.
It adds automatic FPS switching based on your in-game position, on top of a
manual FPS limit.

## Demo

[![Elden Ring FPS Lock — 1440p demo](docs/demo-cover-1440p.jpg)](https://siyuang421-collab.github.io/er-fps-lock/)

▶ [Watch the 1440p demo](https://siyuang421-collab.github.io/er-fps-lock/) · [Download the original MP4](https://github.com/siyuang421-collab/er-fps-lock/releases/download/v1.2/EldenRing-FPS-Lock-Demo-1440p.mp4)

## Features

- **FPS Patch** — lock the game to a custom frame rate (20–60 FPS) via the
  SoulMods DLL symbols `ER_FPS_PATCH_ENABLED` / `ER_FPS_CUSTOM_LIMIT`.
- **Position-Trigger Auto FPS Lock** — define up to 80 points. Walk near an
  *open point* to apply a custom FPS and it stays applied after you leave that
  point, until you reach a *close point*. Deleting the point that is currently
  holding the lock — or clearing the list — restores the native limit right away.
  Points trigger by 3D distance only, on **any map**; the `Map match` row switches
  to same-map-only if a point ever fires wrongly.
- Per-point FPS. Add points from the panel; ticking a point row deletes that
  point, and double-clicking an open-point row changes its FPS.
- **Nearest point wins.** When you are inside several overlapping points the
  nearest one decides, and a close point wins ties, so the FPS never flickers
  between two zones.
- **SoulMods status row** shows whether `soulmods_x64.dll` is loaded and how many
  copies exist (not loaded / 1 copy / N copies). More than one means two timers
  attached to the same game and nothing will lock — close one of them.
- **Emergency unlock `Ctrl+F10`** immediately writes `PATCH_ENABLED = 0` and
  turns both the manual and the position trigger off, without hunting through
  the list.
- The trigger timer runs at 300 ms and compares the real `PATCH_ENABLED` /
  `CUSTOM_LIMIT` values every tick; it only writes when they differ, so an
  external reset (load, teleport, timer reconnect) is corrected automatically.
- FPS Patch and Position Trigger are **mutually exclusive** — enabling one
  while the other is active refuses with a prompt.
- Points persist to a text file across CE restarts and game sessions.
- Closing CE restores native FPS when the position trigger is holding the lock;
  manual mode keeps its limit until you turn it off.

## Files

| File | Language |
|------|----------|
| `er-patched-fps-compact-EN.CT` | English UI |
| `er-patched-fps-compact.CT` | Chinese UI |
| `er-patched-fps-compact-PTBR.CT` | Brazilian Portuguese UI |

All files share the same save data on disk.

## Requirements

- Cheat Engine 7.x
- SoulSplitter (or the LiveSplit SoulSplitter component, a.k.a. "速通计时器").
  It loads `soulmods_x64.dll` into the game, and that module exports the two
  globals this table writes: `ER_FPS_PATCH_ENABLED` (byte) and
  `ER_FPS_CUSTOM_LIMIT` (float). **You never inject a DLL by hand** - just keep
  SoulSplitter attached. If you enable FPS Patch before SoulMods is loaded,
  the row stays on `WAIT (SoulMods)`.

## Usage

1. Start Elden Ring, then start SoulSplitter / the timer so it attaches and
   loads SoulMods.
2. Open the `.CT` file in Cheat Engine — it attaches to `eldenring.exe` on its
   own.
3. **Manual:** tick `FPS Patch [OFF]`, then double-click the `FPS Limit` row
   and enter a value (20–60).
4. **Position trigger:** tick `Enable Position Trigger [OFF]`, then:
   - `➕ Add Open Point` — save current location with a custom FPS
   - `➕ Add Close Point` — save current location to restore native FPS
   - `✏ Set FPS` — change an open point's FPS
   - `🗑 Clear All Points` — wipe all points
   - `Trigger radius (m)` — click to change detection radius (default 5)
   - `Map match` — click to toggle `any map` (default) / `same map only`
5. Tick a row in the open/close list to delete that point; double-click an
   open-point row to change its FPS.

## Where points are saved

The table saves to `%USERPROFILE%\EldenRingFps\er_fps_save.txt`.

`%USERPROFILE%` is resolved by Windows on every machine, so each person gets
their own profile folder. There is no hard-coded username in the table; the
`Points saved to:` row shows the path for that machine. To share points, copy
that `.txt` into the same `%USERPROFILE%\EldenRingFps` folder on the other PC.

## Notes

- **No manual injection.** SoulMods is loaded by SoulSplitter itself; there is no
  separate DLL to inject. If the FPS Patch row shows `WAIT (SoulMods)`, the timer is
  not attached yet and nothing will be limited until it is.
- **Keep exactly one timer running.** SoulSplitter unloads nothing when it exits,
  and Windows treats the same DLL at two different paths as two separate modules.
  If you launch LiveSplit from one copy of `速通计时器` and later from another
  copy in a different folder, the game ends up with two `soulmods_x64.dll`. CE then
  writes into one copy while the other one drives the frame limiter, so the lock
  silently does nothing. The `SoulMods:` row shows `1 copy` when it is clean; if
  it shows 2 or more, close every timer, restart the game, then start one timer.
- **Emergency unlock:** `Ctrl+F10` writes `PATCH_ENABLED = 0` and disables both
  modes immediately, useful if a run gets stuck at a locked frame rate.
- **Any-map by default:** points are matched purely by 3D distance, so a point
  saved on one map still fires when you stand at the same coordinates on another
  map (the map ID is kept only as a label). If coordinate ranges overlap between
  an open world area and a dungeon and a point triggers where it should not, click
  the `Map match` row to switch to `same map only`, which restores the strict
  map-ID comparison.
- Map IDs in the list use SoulSplitter format (e.g. `m11_00_00_00`) and are
  metadata only in the default mode.
- This is a personal speedrun tool, provided as-is.
