# OpenScreen integration — non-gameplay video pipeline

**Date:** 2026-10-25
**Scope:** site walkthroughs and app-window demos only — RSI site tutorials, dayonecitizen.com
feature videos, SC Launcher walkthroughs. **Not** for Star Citizen gameplay footage; see
[Scope boundary](#scope-boundary) below. ShadowPlay stays the gameplay capture path
([video pipeline memory](../../CLAUDE.md), `project_video_pipeline.md`).

Tool: [OpenScreen](https://github.com/getopenscreen/openscreen) — free, MIT-licensed, actively
maintained (4.9k★) screen recorder + editor with a scriptable CLI and an MCP server an agent can
drive directly. Windows capture uses the native Windows Graphics Capture pipeline; system audio
works out of the box.

## Scope boundary

OpenScreen is a generic desktop/window capturer built for app and browser walkthroughs, not a
GPU-level game-capture hook. Star Citizen gameplay (exclusive-fullscreen DX12, HDR, 3440×1440
ultrawide) stays on ShadowPlay → the existing ffmpeg tonemap/crop step → DaVinci. Do not record
live SC gameplay with OpenScreen.

What it's a good fit for, because these are ordinary windowed apps/browser tabs at standard SDR,
not HDR exclusive-fullscreen:
- RSI website walkthroughs (enlist flow, Spectrum navigation, org page)
- dayonecitizen.com / SCH / freeflyevent feature demos
- SC Launcher walkthroughs (the launcher is a windowed desktop app, not the game itself)
- StarHangarApps, SC Ask, blueprint tracker demo clips

## One-time setup (Doc does this himself)

Not something Claude Code should install or execute — installing software and wiring an MCP
server are account/system-level changes. Two options, in order of preference:

1. **Microsoft Store (recommended):** `winget install --source msstore OpenScreen` — auto-updates,
   no SmartScreen warning. **Caveat:** the Store build's folder moves with every update, so it has
   no stable path for the CLI. Fine for the GUI/editor; not for scripting.
2. **Standalone installer (needed for CLI/MCP use):** download `Openscreen.Setup.<version>-x64.exe`
   from the [Releases page](https://github.com/getopenscreen/openscreen/releases) — only from
   there. SmartScreen will flag it unsigned; "More info" → "Run anyway". Installs to
   `%LOCALAPPDATA%\Programs\Openscreen\Openscreen.exe` (per-user) by default.

Then wire the MCP server so a Claude Code session can drive it directly:
```
claude mcp add openscreen -- "%LOCALAPPDATA%\Programs\Openscreen\Openscreen.exe" mcp
```
(adjust the path if installed for all users: `C:\Program Files\Openscreen\Openscreen.exe`)

Or let the packaged skill do both steps:
```
npx skills add getopenscreen/openscreen --skill openscreen-demo -y
```
This installs OpenScreen (asks first) and adds the MCP server, then says to open a new
Claude Code session and say "continue the OpenScreen demo" — an agent only sees new MCP tools
in a fresh session.

## Where this slots into the existing pipeline

`generate_script.py` and `render_tts.py` (Andrew Neural TTS, +15% rate, 200ms pause) are
unchanged — every video still starts from a written script and a pre-rendered narration MP3,
same as today's gameplay videos. Doc's existing method of recording silently with narration
in earbuds (mic off, pacing actions to the pre-rendered audio) still applies — OpenScreen just
replaces *what does the recording and rough edit* for this content type:

| Step | Gameplay videos (unchanged) | Site/app demos (new) |
|---|---|---|
| Script + TTS narration | `generate_script.py` → `render_tts.py` | same, unchanged |
| Raw capture | ShadowPlay (HEVC HDR ultrawide) | `openscreen record --window "<title>" --cursor editable-overlay --project <slug>.openscreen` |
| Transcode | ffmpeg tonemap/crop (`project_video_pipeline.md`) | not needed — SDR app window, no HDR tonemap |
| Rough edit | DaVinci (manual) | OpenScreen editor: zooms, crop, annotations — or scripted via the project JSON (see CLI example below) |
| Final narration mix + polish | DaVinci | **unconfirmed, verify after install:** the CLI shows no documented way to import an external MP3 as a track — `importMedia`/`addAudio` are MCP agent tools, not CLI flags. Likely needs either the OpenScreen editor GUI or an agent-driven MCP session for this step. Simple single-shot demos with short narration can instead skip this entirely and finish in DaVinci as today, using OpenScreen only for the capture + auto-zoom pass. |
| Captions | n/a (YouTube auto-captions) | `openscreen captions` (on-device Whisper) if useful — but since narration is pre-written and pre-rendered, captions can likely be generated faster from `script.txt` directly; evaluate after a first real take whether Whisper-on-the-recording is actually worth it over reusing the script text |
| Export | — | `openscreen export <slug>.openscreen -o <slug>.mp4 --auto-zoom` |

## CLI quick reference (confirmed from docs, 2026-10-25)

```powershell
# List windows/displays/mics/cameras to pick exact --window text
Openscreen.exe sources --json

# Record one section silently (no --mic — matches the "narration in earbuds" method)
Openscreen.exe record --window "RSI Launcher" --cursor editable-overlay --project launcher-intro.openscreen --json

# Add a manual zoom/annotation by editing the project JSON directly (example from OpenScreen docs)
node -e "..."   # see https://getopenscreen.com/docs/cli/#example-an-automated-product-demo

# Burn in captions transcribed from the recording's own audio (only if audio was captured)
Openscreen.exe captions launcher-intro.openscreen --json

# Export, with clicks auto-zoomed
Openscreen.exe export launcher-intro.openscreen -o launcher-intro.mp4 --auto-zoom --json
```

CLI limitations worth knowing before relying on it: MP4 export is H.264 only (no bitrate/codec
control), captions burn into the video (no subtitle file output), and it needs a real desktop
session — no headless/CI recording.

## Agent-driven mode (the actual "wire the skill in" ask)

Once the MCP server is added, a Claude Code session with the `openscreen-demo` skill installed
gets tools: `listSources`, `startRecording`, `stopRecording`, `setPointerTrack`, `transcribe`,
zoom/annotation edits, `exportVideo`, `exportAudio`, `createProject`. This lets an agent plan a
storyboard from the written script, record each section, add zooms at the right beats, and export
— without Doc hand-editing in DaVinci.

**Model-routing note:** per the repo's routing policy, this kind of mechanical production work
(not judgment) belongs on Opus/Sonnet, not Fable — a Sonnet session with the OpenScreen MCP tools
is the right place to run an actual demo-production session once this is installed, not a Fable
session.

**Not yet verified, flag before relying on it for a real video:**
1. Whether the MCP agent tools can import the externally-rendered `narration_final.mp3` as a
   track (the docs mention `importMedia`/`addAudio` for "a voiceover added" but don't fully spec
   this for a *pre-written, pre-timed* narration vs. one recorded live through the mic).
2. Whether recording an ultrawide 3440×1440 SDR window (not fullscreen exclusive) looks right
   without manual crop — worth a short test take before trusting it for a real tutorial.

## Next step

This is groundwork only — nothing installed, nothing shipped. First real use should be a short,
low-stakes test (e.g. a 30–60s RSI enlist-flow walkthrough) to confirm the two open questions
above before committing a real tutorial script to this path.
