# Ghost House (plugin)

The Ghost House house-beat tracker (web app) as a VST3 / AU / Standalone instrument. A copy of Block Step's plugin
(`../BlockStep`, left untouched) with its own codes (PLUGIN_CODE Ghse, io.ghostblock.ghosthouse), kit and swing.

- `data/index.html` is the same page as the web app (Ghost Money UI). Inside the plugin it detects JUCE
  (`window.__JUCE__`) and hands sound, transport and saving to C++ (events `bs_state`, `bs_audition`,
  `bs_transport`, `bs_seek`, `bs_ready` in; `bs_restore`, `bs_pos` out).
- `GhostHouseEngine.h`: sample-accurate sequencer + one-shot sampler, synced to host ppq (or its own clock when the
  host is stopped), all tracker FX, swing (odd 16ths late by (swing-50)/50 of a step, also baked into DRAG MIDI), per-channel choke, background mp3 decoding (exact 1105-sample MP3 delay removed).
- `data/sounds`: Brandon's GhostBlock kit (296) + the house pack (120, synthesised from scratch by the web app's
  `make_pack.py`; nothing from Block Step). `data/allman.json` is the page's KITMAN (same order: the page's sound indices = the engine's).
- Native strip: DRAG MIDI (GM drum notes), DAW sync status, UNLOCK (demo gate like every GhostBlock plugin).
- Off in the main build (`GHOSTY_GHOSTHOUSE=OFF`); `.github/workflows/ghosthouse-mac.yml` builds it alone on the
  `ghosthouse` branch when `GhostHouse/BUILD` changes. Engine tests: `tests/EngineTests.cpp` (all pass on Linux).
- Not yet: Windows (needs the WebView2 SDK on the runner), Gumroad product ID (`STORE_GHOSTHOUSE`; until then the
  bundle key unlocks it).

## Piano
The 🎹 PIANO sound is the Salamander Grand Piano V2 (Yamaha C5) by Alexander Holm, licensed CC BY 3.0 (https://creativecommons.org/licenses/by/3.0/). 22 notes, trimmed and re-encoded (`data/sounds/pn-*.mp3`); every key plays from the nearest one.

## Piano sound bank (credits and licenses)
All free to use in a commercial plugin; every library's license was checked before use (2026-10-28).
- GRAND: Salamander Grand Piano V2 by Alexander Holm, CC BY 3.0
- UPRIGHT: Upright Piano KW (FreePats), CC0. HAUNTED, FROZEN and BACKWARDS are this piano run through effects.
- HONKY-TONK: Old Piano FB, a Francis Bacon player piano recorded by Piotr Barcz (FreePats), CC0. ON FIRE and BROKEN TAPE are this piano run through effects.
- WURLITZER, CP80, PIANET: Greg Sullivan E-Pianos, CC BY 3.0
- FM PIANO: FM Piano 2 (FreePats), CC0
- HARPSICHORD: Versilian Community Sample Library (VCSL), CC0
Notes are about one every minor third, trimmed and re-encoded as mp3 (`data/sounds/ps-*.mp3`); each key plays from the nearest one.

## STUDIO VIEW (build 110, owner 2026-12-01)
The ▤ STUDIO VIEW button at the left of the tool bar (or **Tab**) switches the grid to a DAW-style sequencer (like Ableton / FL / Logic):
one **track** per channel running left to right, time across the top, a **velocity lane** underneath. Same pattern, same notes,
same sound; only the layout changes. The view is a look (`gb_view`, like LINES): the plugin opens in whichever view was used last.
- Track headers: name, sound, **M** (mute) / **S** (solo, Alt+click: only this one), a volume bar to drag. **Double-click a name to
  rename it** (KICK, SNARE, HAT…); right-click a header for the channel window (pan, lock, select its notes). Names are saved with the
  project (`chn`, in `xJson`) and show in the tracker's header too. **＋ ADD TRACK** under the last track.
- Drawing on a track plays that track's own drum and sound (the nearest hit on it); an empty track named after a drum ("Snare") draws that drum.
- Every FL tool letter and shortcut works (P B N D T C E Z Y, Cmd+C/V/X/B/D/A/Z/L/U/P, Delete, Space, PgUp/PgDn zoom, Alt+wheel
  velocity, Cmd+wheel zoom). Here ← → is time and ↑ ↓ is the track: Shift/Alt+arrows move the selection, Cmd+←/→ by a bar; NUDGE uses ← →.
- Notes: drag to move (Shift / Alt-drag copies, Alt = no snap), drag the right edge for length.
- Ruler: click sets where PLAY starts (or jumps there while playing), drag draws the loop, right-click removes it, double-click fits the pattern.
- Code: the end of the page's script (`STUDIO VIEW`: `setProView`, `drawPro`, `proDown`…) draws on `<canvas id="proCv">` in `#proWrap`.
- Right-click a track header: the whole sound browser for that track (the pick goes on every hit of the track; an empty track draws it). The ⋯ button opens the channel window (pan, lock, select its notes).
- The VIEW slider and ▦ MINI / FULL zoom the studio view too (MINI: the whole pattern, smaller tracks).

## CRAZY MODE (owner 2026-12-01)
☢ CRAZY (next to GENERATE) is a switch, remembered (`gb_crazy`). Off = every generator exactly as before. On = after GENERATE / VAR / BREAKS / MORE BREAKS / SONG / MAKE ME A TRACK (Ghost House: its house engine) a seeded pass (`crazyApply`) uses everything in the banks GENERATE uses: FX / vocals / laughs at phrase ends, vocal chops, a loop under a phrase now and then, reverse suck-ins, crashes on big downbeats, and some hats / percs / ghost notes turned into sounds from any other drum. Kick and backbeat are never touched; keyed sounds follow the song key. It uses empty channels (adds up to 2).

## DROP A SAMPLE ON A LANE (owner 2026-12-02)
Drag a sound from FL Studio's browser (or Finder) onto a lane (a tracker channel or a STUDIO VIEW track): the lane under the pointer lights up (`#laneHi`); on drop the file is saved in MY BANKS (bank "DROPPED SOUNDS", via `bs_bank_drop`) and, when `bs_banks` comes back with it, every note on that lane switches to it (`ldAssign`: i/s set, sm=1; muted notes and muted lanes stay muted; the beat keeps playing; an empty lane draws it next). The lane's own drum decides the new sound's type. A folder, or a drop anywhere that isn't a lane: MY BANKS as before. Drum page only. WAV, AIFF, FLAC, MP3, OGG.
