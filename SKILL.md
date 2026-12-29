---
name: roblox-viral-shorts
description: >-
  Use this skill when the user wants to make a viral Hindi/Hinglish or English
  Roblox-style 9:16 3D animated YouTube Short (funny animations, "In This Town"
  absurd-rule stories, mystery twists, or emotional comebacks) inspired by
  channels like BLOCKVERSE TV. Always produces real frame-by-frame 3D animated
  MP4 videos using the installed blocky-shorts engine (Three.js in headless
  Chrome + ffmpeg + SFX) — never still-image slideshows.
---

# Viral Roblox Shorts Skill (`blocky-shorts` Engine Wrapper)

Produces real frame-by-frame **vertical `9:16` 3D animated Shorts** (720×1280,
30 FPS, H.264 MP4, `-14 LUFS` audio with auto-placed SFX & optional voice-over)
using the installed **`blocky-shorts`** Three.js engine — **no Blender and no
Roblox Studio required**.

> **Core rule:** Never substitute still images with zoom/pan (Ken Burns). Always
> build and render real 3D animated frames via `blocky-shorts/scripts/render.mjs`
> and encode with `blocky-shorts/scripts/bs.py`.

---

## Verified Local Paths (Windows)
- **Engine skill:** `C:\Users\AFX\.gemini\config\skills\blocky-shorts`
- **Python:** `C:\Users\AFX\AppData\Local\Python\bin\python.exe`
- **FFmpeg:** Ensure `ffmpeg.exe` is in `PATH` (copy from `imageio_ffmpeg` if missing):
  ```powershell
  $ffDir = "<scratch>\bin"
  New-Item -ItemType Directory -Force -Path $ffDir | Out-Null
  if (-not (Test-Path "$ffDir\ffmpeg.exe")) {
    Copy-Item (& "C:\Users\AFX\AppData\Local\Python\bin\python.exe" -c "import imageio_ffmpeg; print(imageio_ffmpeg.get_ffmpeg_exe())") "$ffDir\ffmpeg.exe" -Force
  }
  $env:PATH = "$ffDir;$env:PATH"
  ```
- **Projects root:** `C:\Users\AFX\.gemini\antigravity\scratch\blocky\<slug>`

*(Always read `C:\Users\AFX\.gemini\config\skills\blocky-shorts\SKILL.md`,
`references/story-formula.md`, `references/storyboard.md`, and
`references/library.md` before writing a new `story.json`.)*

---

## End-to-End Production Workflow

### Step 1: Viral Concept & Script ("In This Town" Style)
Pick a proven BLOCKVERSE TV / viral RBX Shorts archetype:
1. **Absurd Rule / Chaos** *(Highest viral ceiling)* — *"In this town, when you [everyday action], [visible chaos] happens!"*
2. **Mystery / Numbered Twist** — *"In this town, rule #7 was broken…"*
3. **Powers / Authority Ban** — Kid exploits the rule → Mayor bans it → Ironic accident triggers it for everyone.
4. **Emotional / Comeback** — Underdog gets mocked → Clever twist flips the town.

**Script rules (staccato pacing, 15–35s):**
- Short caption chunks (1–3 words per line), with `*highlighted*` yellow words.
- **0–3s Hook:** Start straight on the absurd rule (never "Hello guys").
- **Rule of three:** Show 3 fast escalating beats on different sets/angles.
- **Ban / Escalation:** Authority figure reacts (podium, `sign`, `stamp`).
- **Deadpan punchline:** Unexpected callback ending with a `crash` zoom + `glint`.
- Show the script and shot list to the user for quick approval (unless they say "go").

### Step 2: Initialize Project & Build `story.json`
```powershell
$skill = "C:\Users\AFX\.gemini\config\skills\blocky-shorts"
$proj  = "C:\Users\AFX\.gemini\antigravity\scratch\blocky\<slug>"
& "C:\Users\AFX\AppData\Local\Python\bin\python.exe" "$skill\scripts\bs.py" init $proj
```
Write `$proj\story.json` following `blocky-shorts/examples/clap-town/story.json`:
- **Cut every 0.5–1.5s** (1–3 lines per shot).
- **Every shot moves** (`push`, `crane-up`, `track`, `orbit`, `whip`, `crash`).
- **Vary angles & sets** (`plaza`, `classroom`, `street`, `living_room`, `bedroom`, `office`, `farm`, `clinic`, `studio`).
- **Add pop-in graphics** (`sign`, `stamp`, `bulb`, `icon`, `title`) and **SFX cues**.
- **Add `mood` flips** (`day` / `sunset` / `night`) when the rule triggers.

### Step 3: Timing (Voice-Over or Estimate)
- **If user uploads an ElevenLabs MP3:** Save to `$proj\audio\vo.mp3` and run:
  ```powershell
  & "C:\Users\AFX\AppData\Local\Python\bin\python.exe" "$skill\scripts\bs.py" align $proj
  ```
- **If no VO yet:** Run estimate timing (can re-time later when VO arrives):
  ```powershell
  & "C:\Users\AFX\AppData\Local\Python\bin\python.exe" "$skill\scripts\bs.py" estimate $proj
  ```
- Optionally export `$proj\build\vo_script.txt` via `bs.py script $proj` for ElevenLabs (warm deadpan storyteller, speed `1.05–1.15`).

### Step 4: Validate & Preview Sheet (Mandatory QA)
```powershell
node "$skill\scripts\render.mjs" check $proj
node "$skill\scripts\render.mjs" preview $proj
```
Open `$proj\build\preview\sheet.jpg` with `read_file` and verify:
- Zero warnings from `check`.
- Characters are framed cleanly (no clipped heads, no backs of heads, readable faces).
- Captions don't overlap important props/faces.
- Lighting flips, pops, stamps, and signs are clearly visible.
Fix `story.json` and re-preview until clean.

### Step 5: Frame-by-Frame 3D Render (Resumable)
```powershell
node "$skill\scripts\render.mjs" frames $proj --budget 280
```
If it prints `PAUSED: N frames left`, re-run the exact same command until it prints `DONE: all N frames`.

### Step 6: Mix SFX (+ Optional VO/Music) & Encode Final MP4
```powershell
node "$skill\scripts\render.mjs" check $proj
& "C:\Users\AFX\AppData\Local\Python\bin\python.exe" "$skill\scripts\bs.py" mix $proj
& "C:\Users\AFX\AppData\Local\Python\bin\python.exe" "$skill\scripts\bs.py" encode $proj
```
Output: `$proj\out\<title>.mp4` (`720×1280 @ 30fps`, H.264 + AAC, `-14 LUFS`).

### Step 7: Deliver & Iterate
Give the user clickable `file://` links to:
1. Final MP4 (`out/<title>.mp4`)
2. Preview contact sheet (`build/preview/sheet.jpg`)
3. Optional VO script (`build/vo_script.txt`)

Offer quick targeted tweaks (e.g., brighten night shots, punchier ending, swap a set, or sync an ElevenLabs MP3).
