# Lightshow Studio

Describe a light scene, get a timeline synced to your track, send it as Art-Net to the Laserworld ShowNET (-> DMX). Runs locally.

## Start
- Windows: double-click `start.bat` · Mac/Linux: `./start.sh` (needs Python 3.10+). Opens http://127.0.0.1:8765.
- Output starts OFF every time. Switch it on in the top bar once Settings has your ShowNET IP.

## Hardware (DS-1000RGB MK3 / ShowNET)
1. Laserworld Admin Tool: set the DMX port to OUT, "Store Data". Give the laser a fixed IP on a dedicated network (laptop on the same subnet).
2. Wire the DMX out of the laser to your lights (daisy chain, terminator at the end).
3. In the app: Settings -> Discover nodes -> Use. Then Output ON.
4. The laser also uses DMX channels in the same universe; patch it in the Rig tab so addresses don't overlap.
   The built-in laser profile is a generic template: replace it with the real ShowNET channel table (Rig -> Edit profile, or ask Claude to build it from the manual).

## Using it
- **Rig**: add lights (search library, mode, start address; mark rentals). Unknown light? New profile, import QLC+ .qxf, or tell Claude.
- **Control**: faders, colour, pan/tilt pad, raw channels, looks. Everything is manually overridable; Release hands control back to the show.
- **Show**: upload a track (auto BPM/beat grid), double-click a lane to add clips, drag to move/resize, edit parameters on the right.
- **Claude tab**: describe things in plain language ("moving heads white, tilt down to up over 8 beats, pan -90 to +90, then free move from the drop"). Needs the Claude Code CLI logged in (no API key).
- **Camera** (webcam): calibrates pan/tilt offsets and per-light colour response; saved per fixture and in shared memory for all chats.
- **MCP**: connect an external Claude Code: `claude mcp add --transport http lightshow http://127.0.0.1:8766/mcp`.

## Laser safety
Camera on = every laser output is forced to 0 in software, arming is refused. The laser starts disarmed, only the UI can arm it (never MCP/Claude), PANIC blacks out and disarms.
Don't rely on software alone near a camera or audience: unplug/keylock the laser when testing with a camera.

## Known limits
Real-hardware items not yet verified: ShowNET Art-Net->DMX on your rig, real webcam calibration, embedded chat against your logged-in CLI.
Tests: `pytest tests/`; `python tests/e2e_mcp.py` against a test server (see CLAUDE.md).

## Smart analysis (Show tab → "Smart analysis")
Runs automatically after upload (lite estimate) and can be re-run with real stems. Finds stems/activity (vocals, drums, bass, other), kick/snare/hat events,
vocal phrases, builds, breakdowns, section roles and (optionally) lyrics with word timing. "Draft show from analysis" builds `Auto …` lanes (never lasers).
Optional installs, one click in the panel: Demucs (real stems, big download incl. PyTorch) and faster-whisper (lyrics, downloads a model on first use).
MCP tools: smart_analyze, get_smart_analysis, smart_capabilities, draft_show.

## Updating
Settings tab → Update: choose the new `lightstudio.zip` (or drop it on the card, or paste an https link). Your data stays, the old code is backed up, packages are
installed if needed and the app restarts itself (DMX output starts OFF). Roll back from the same card. Offline: `python -m app.updater lightstudio.zip`.
Mac: the .app only overwrites an updated install when the .app itself carries a newer version (app/VERSION).

## Lamp test

`python tests/lamp_test.py` walks through every function of every connected lamp (Compar, Burst, Derby, Micro Spot; Flash and Wall wash with `--include-all`).
Each new phase starts with Compar 1 flashing its ring red twice, then Compar 2 twice. Lasers and fog machines are never touched.
Use `--dry` to print the plan without sending anything, `--only derby` for one lamp type, `--pause` to wait after each type.

### 0.5.4
- Waveform / drops / builds drifted up to 15 s on long tracks (energy curves were 10.77 values/s, now exactly 10/s). Old analyses are repaired automatically on load.
- "Let Claude build the show": build in the app or copy a full prompt (rig, analysis, laser, MCP connection) for a Claude desktop session. Claude may programme the laser (never arm it).
- `check_variety` and `get_laser_patterns` MCP tools; Settings > Laser patterns imports ILDA files by number.
- 0.5.5: built-in catalogue of the 131 standard ShowNET ILDA patterns (number, look, animated or not), so Claude can pick laser patterns by shape without importing anything.
- 0.5.6: laser catalogue now includes your own patterns 077-090 (text/logo/wipes).
- 0.5.7: Claude can ask questions first (none / general / everything incl. how to use the laser), chosen in the 'Let Claude build the show' dialog.
- 0.5.8: more control for Claude: add_clips (batch), blip (1 ms+, floored to one DMX frame), get_clips, remove_clips; clips shorter than a frame are never lost.
- 0.5.9: tempo fix: tracker locking on 2/3 of the real tempo (117 instead of ~178 BPM on fast hardcore/DnB) is detected and corrected.
