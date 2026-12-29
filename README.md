# Roblox Viral Shorts Skill

An Antigravity agent skill for creating **vertical `9:16` 3D animated Roblox-style YouTube Shorts** — inspired by the viral *"In This Town…"* absurd-rule storytelling format.

Powered by the **`blocky-shorts`** Three.js + headless Chrome + ffmpeg rendering engine (**no Blender and no Roblox Studio required**). Every frame is rendered in 3D, paired with expressive character faces, dynamic camera moves, pop-in graphics, word-by-word captions, and auto-placed sound effects.

---

## Features

- **Real Frame-by-Frame 3D Animation:** Renders `720×1280` @ `30 FPS` H.264 MP4 videos using Three.js in headless Chrome — no still-image slideshows.
- **"In This Town" Viral Script Formula:** Fast staccato pacing (`0.5–1.5s` cuts), 0–3s hook, rule-of-three escalation, authority ban, and deadpan twist ending.
- **Ready-Made 3D Sets & Characters:** Plaza (with optional podium stage), classroom, clinic, office, street, living room, bedroom, farm, and studio, plus 21 character presets, 28 expressions, and 40+ actions.
- **Voice-Over Sync & SFX:** Export clean scripts for ElevenLabs (or any TTS), align MP3 voice-overs automatically, and mix 27 built-in sound effects normalized to `-14 LUFS`.
- **Mandatory Preview QA:** Generates a 3-frames-per-shot contact sheet (`build/preview/sheet.jpg`) before the full render.

---

## Repository Contents

- [`SKILL.md`](./SKILL.md) — The Antigravity skill definition and end-to-end production workflow.

---

## Requirements

- [Antigravity](https://antigravity.google) with the **`blocky-shorts`** 3D engine skill installed
- **Node.js** (v22+ recommended for built-in WebSocket)
- **Google Chrome** (for headless WebGL rendering)
- **Python 3.10+** (`numpy`, `pillow`, `imageio-ffmpeg` or system `ffmpeg`)

---

## Installation

1. Copy `SKILL.md` into your global Antigravity skills folder:
   - **Windows:** `%USERPROFILE%\.gemini\config\skills\roblox-viral-shorts\SKILL.md`
   - **macOS / Linux:** `~/.gemini/config/skills/roblox-viral-shorts/SKILL.md`
2. Ensure the companion `blocky-shorts` skill folder is installed alongside it under `skills/blocky-shorts/`.
3. Update the local paths in `SKILL.md` if your username or Python location differs.

---

## Quick Usage

Ask your agent:

> *"Use the `roblox-viral-shorts` skill to make a short about: In this town, when you check your phone, everyone freezes!"*

Workflow stages:
1. **Script approval** (staccato chunks + `*yellow*` highlights + shot list)
2. **`story.json` build** + `render.mjs check`
3. **Preview contact sheet** (`build/preview/sheet.jpg`)
4. **Full 3D frame render** (`render.mjs frames --budget 280`, resumable)
5. **Mix SFX/VO & encode final MP4** (`bs.py mix` → `bs.py encode`)

---

## License

Provided for personal and creative use. Make original stories and use licensed voice-overs and music.
