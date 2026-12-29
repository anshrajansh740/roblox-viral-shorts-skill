# Roblox Viral Shorts Skill

An AI coding-agent skill for creating **vertical `9:16` 3D animated Roblox-style YouTube Shorts** — inspired by the viral *"In This Town…"* absurd-rule storytelling format.

Powered by the **`blocky-shorts`** Three.js + headless Chrome + ffmpeg rendering engine (**no Blender and no Roblox Studio required**). Every frame is rendered in 3D, paired with expressive character faces, dynamic camera moves, pop-in graphics, word-by-word captions, and auto-placed sound effects.

---

## Supported Coding Agents

This skill works with **all major AI coding agents**:

| Coding Agent | Skill / Instruction Path |
| :--- | :--- |
| **Google Antigravity** | Windows: `%USERPROFILE%\.gemini\config\skills\roblox-viral-shorts\SKILL.md`<br>macOS/Linux: `~/.gemini/config/skills/roblox-viral-shorts/SKILL.md` |
| **Claude Code** | `~/.claude/skills/roblox-viral-shorts/SKILL.md` (or `.claude/skills/` in repo) |
| **Cursor** | `.cursor/rules/roblox-viral-shorts.mdc` (copy contents of `SKILL.md`) |
| **OpenAI Codex** | `~/.codex/skills/roblox-viral-shorts/SKILL.md` (or attach in `AGENTS.md`) |
| **Gemini CLI** | `~/.gemini/skills/roblox-viral-shorts/SKILL.md` |
| **GitHub Copilot / Any Agent** | Paste or reference `SKILL.md` in `.github/copilot-instructions.md` or `AGENTS.md` |

> **Companion engine:** Place the **`blocky-shorts`** skill folder alongside `roblox-viral-shorts` (e.g. `skills/blocky-shorts/`).

---

## Requirements

| Requirement | Version / Package | Purpose |
| :--- | :--- | :--- |
| **Node.js** | `v22+` (recommended for built-in WebSocket) | Runs `render.mjs` DevTools bridge |
| **Google Chrome** | Latest stable | Headless WebGL 3D rendering |
| **Python** | `3.10+` | Runs `bs.py` timing, audio mix & encode |
| **Python packages** | `pip install -r requirements.txt` (`numpy`, `pillow`, `imageio`, `imageio-ffmpeg`) | Audio/image handling + bundled FFmpeg binary |
| **FFmpeg** | System `ffmpeg` on `PATH` *(or from `imageio-ffmpeg`)* | Encodes final H.264/AAC MP4 (`-14 LUFS`) |
| **ElevenLabs** *(optional)* | Any TTS or uploaded `.mp3` | Voice-over narration sync |

---

## One-Click Prompt for Any Coding Agent

Copy and paste this into **Antigravity, Claude Code, Cursor, Codex, or any coding agent**:

```text
Set up the "roblox-viral-shorts" skill from:
https://github.com/anshrajansh740/roblox-viral-shorts-skill

Requirements to verify and install:
1. Check Node.js (v22+ recommended) and Google Chrome availability.
2. Check Python 3.10+ and install: pip install -r requirements.txt
   (numpy, pillow, imageio, imageio-ffmpeg)
3. Ensure ffmpeg is available on PATH (or expose the binary from imageio_ffmpeg).
4. Install SKILL.md into the correct skills folder for this coding agent
   (Antigravity / Claude Code / Cursor / Codex / Gemini CLI).
5. Confirm the companion `blocky-shorts` skill folder is present alongside it.
6. Update the local paths in SKILL.md to match this machine and validate with:
   node <blocky-shorts>/scripts/render.mjs check <project>
```

---

## Features

- **Real Frame-by-Frame 3D Animation:** Renders `720×1280` @ `30 FPS` H.264 MP4 videos using Three.js in headless Chrome — no still-image slideshows.
- **"In This Town" Viral Script Formula:** Fast staccato pacing (`0.5–1.5s` cuts), 0–3s hook, rule-of-three escalation, authority ban, and deadpan twist ending.
- **Ready-Made 3D Sets & Characters:** Plaza (with optional podium stage), classroom, clinic, office, street, living room, bedroom, farm, and studio, plus 21 character presets, 28 expressions, and 40+ actions.
- **Voice-Over Sync & SFX:** Export clean scripts for ElevenLabs (or any TTS), align MP3 voice-overs automatically, and mix 27 built-in sound effects normalized to `-14 LUFS`.
- **Mandatory Preview QA:** Generates a 3-frames-per-shot contact sheet (`build/preview/sheet.jpg`) before the full render.

---

## Repository Contents

- [`SKILL.md`](./SKILL.md) — The skill definition and end-to-end production workflow.
- [`requirements.txt`](./requirements.txt) — Python dependencies required for audio mixing and encoding.

---

## Quick Usage

Ask your coding agent:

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
