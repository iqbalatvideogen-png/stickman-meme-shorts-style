---
name: stickman-meme-shorts-style
description: >-
  Produces vertical-first relatable comedy Shorts with stick figures: a big expressive head on a thin
  stick body, a layered little world, fast cuts every 0.8–1.6 s, an accordion camera that pushes in
  and springs back on reactions, POV inserts, time cards, and punch captions in thick outlined
  letters. Ships a runnable deterministic Canvas2D scene (9:16 first, 16:9 too) with spring zoom
  camera, shot list export, caption wrap and safe zones, a shot-dwell checker and a mouth-envelope
  script for talking characters, plus variations (night kitchen, office, pastel, neon, black-and-white
  newspaper). Use when the user asks for "meme shorts", "relatable stickman shorts", "stick figure
  comedy for TikTok/Reels/Shorts", "POV memes animated", "me at 3 AM type video", "funny stickman
  short", or "relatable animation channel".
---

# Stickman meme shorts

Fast, relatable, vertical. A short is one observation ("me at 1 AM opening the fridge again") told in 6–12 cuts with a punchline turn. The character's oversized head carries the acting; the camera breathes in and out like an accordion on each reaction; captions say the inner voice in as few words as possible.

## When to use

- 8–40 s Shorts/Reels/TikToks built on everyday situations, work life, school, family, internet habits.
- Series with one recurring character and a repeatable format ("ME WHEN…").
- Testing many ideas cheaply: one template, new shot list.

## When not to use

- The content must teach something step by step: `stickman-minimal-style` or `stickman-talking-host-style`.
- Dark, tense storytelling: `stickman-survival-thriller-style`.
- Wordless physical comedy on a computer desktop: `stickman-desktop-action-style`.
- Captions are the whole visual: `kinetic-typography-style`.

## Inputs

| Input | Default |
|---|---|
| The situation and the turn (setup → escalation → punch) | required |
| Format | 9:16, 10–20 s; 16:9 version optional |
| Audio | SFX-led with optional VO; for VO use `voiceover-direction` preset "Shorts" with `[deadpan]`, `[whispers]` for the inner voice |
| Character | the template's big-head stick figure (hair tuft, skin `#F6E7D3`) |
| Variation | Night kitchen |

## Workflow

1. **Gates.** Topic (the situation) → outline (the beat sheet below) → script (captions + VO lines) → voice sample if VO → style + animated sample → first full short → batch production. Record in `brief.md` `## Decisions`. Research is light: if a caption states a fact or statistic, it must be in `research/ledger.md`; otherwise keep captions as opinions/feelings.
2. **Beat sheet** (8–12 shots): `establish` (who, where, 1–1.5 s) → `want` → `attempt` → `reveal/POV` → `reaction` (push-in) → `time card` → `repeat/escalate` → `extreme close-up` → `punch` (turn) → optional `tag` (button shot, 1–1.5 s). The punch arrives by 70–85 % of the runtime.
3. **Captions.** Write each as the character's inner voice, ≤ 5 words, caps, no full stops except for deadpan effect ("FINE."). Quotation marks for things they tell themselves ('"NOT HUNGRY"').
4. **Shot list** in `storyboard/shots.json` with `camera` = `wide | track | face | pov | eyes | card` and a zoom pair `z: [from, to]`. Check dwell: `python3 scripts/check_shot_dwell.py storyboard/shots.json --max 2.0 --min 0.5`.
5. **Scene.** Copy `templates/scene.html`, edit `SHOTS`, the world layout `WL` and the character poses per shot. Talking character: `python3 scripts/mouth_envelope.py voice/voice.wav --out scenes/mouth.json` and map 0/1/2 to the face `mouth` values `flat`/`o`/`open`.
6. **Sample → approval → full short.** Render 9:16 first, then 16:9 if wanted. Mix with `sound-design-mix` (SFX first, VO, then music), review with `video-quality-review`, package with `youtube-publishing-kit`.

## Style bible

**Palette (Night kitchen)**

| Role | Hex |
|---|---|
| Ink / outlines | `#1A1418` |
| Skin (head) | `#F6E7D3` |
| Wall gradient | `#3D3557` → `#5B4C78` |
| Floor | `#2A2438` |
| Fridge | `#E8ECEF`; fridge light `#D9F6FF` |
| Card / sticky note | `#FFD23F` |
| Accent | `#E8473C` |
| Caption fill / outline | `#FFFFFF` / `#1A1418` |

**Character.** Head radius 0.62 rig units (about 2× a normal stick head), body line width 0.09 units, tiny hands. Eyes are the main actors: wide for hope, squint for suspicion, half-lid for defeat. One hair tuft (3 strokes) as identity. Hold a held prop with IK so the hand stays on it.

**Shots and cuts.**
- Shot length 0.8–1.6 s (hard max 2.0 s, checked by `check_shot_dwell.py`). Cuts are hard; no dissolves.
- Each shot has a start and end zoom; zoom reaches its target with `spring(dt, 10, 6.5)`: overshoot ≈ 6 %, settle ≈ 0.45 s. This is the accordion: push in for reaction (1.5–2.3×), spring back out on the next wide (0.95–1.15×).
- Face/eyes shots centre the head at 40 % frame height; captions go low.
- POV shot: the camera is the character's eyes; frame the object, no character, slight 1 % handheld drift (seeded sine).
- Time card: full-screen `#FFD23F` card with "X MINUTES LATER" in outlined letters, 1.0 s, with a page-flip SFX.

**Punch captions.**
- Font: the template's stroke lettering (original), white fill, 7–9 px dark outline, 6 px drop shadow; cap height 78–92 px in 9:16.
- Pop in: scale 1.25 → 1 with `E.back` over 0.18 s; stay for the whole shot; no word-by-word reveal.
- Wrap greedy to 80 % width, line spacing 1.45, max 3 lines. Default position y≈300 (top third) for wide shots, y≈1450 for face/eyes shots so the face stays clear.
- 9:16 safe area for platform UI: keep captions and faces inside x 72–1008, y 140–1700.

**Timing of jokes.** Leave 0.3–0.5 s of silence before the punch caption; land the punch on a cut, not mid-shot. The last shot holds 1.2–1.6 s so the joke registers before the loop.

**SFX palette** (the core of the audio): fridge door suction and hum, light buzz, footstep shuffles, zoom "whoosh-in" on push-ins (−18 dB), record-scratch or bass drop for the turn (once), page flip for time cards, crunch/bite for the tag. Music: a short loop under −12 dB or none; on the punch, cut the music for 0.5 s.

## Variations

1. **Night kitchen** (default palette above).
2. **Office fluorescent**: walls `#DDE3E6` → `#C9D2D6`, floor `#8E9AA0`, ink `#20262B`, card `#FFE45E`, accent `#2F7BEF`; flicker light 2 % at 0.7 Hz.
3. **Pastel bedroom**: walls `#F7D9E3` → `#E8C7F0`, floor `#C9A7C7`, ink `#2B1E2F`, accent `#FF5D8F`.
4. **Neon gamer**: background `#0D0A1A`, rim light `#00F0FF` and `#FF2FD1` drawn as 3× wide low-alpha strokes behind the outline, caption outline `#0D0A1A` with cyan shadow.
5. **Newspaper B/W**: paper `#F1EEE6`, ink `#151515`, halftone dots (seeded) on shadows, red `#D62828` only on the punch caption.

## The template

`templates/scene.html`: 12.5 s sample "The 1 AM fridge check": 11 shots (wide, walking, fridge open, POV of the same three things, stare, door close, time card, open again, POV again with a "STOP." note, extreme close-up of the eyes, end shot eating mustard with a spoon). Spring-zoom camera per shot, punch captions, shot list exported as `window.__scene.shots` for the dwell checker. See `references/stick-rig.md` and `references/camera-and-cuts.md`.

## Quality checklist

- [ ] First frame is readable as a joke setup without sound (caption + situation).
- [ ] `check_shot_dwell.py --max 2.0` passes; no shot under 0.5 s unless it is a deliberate flash.
- [ ] Every push-in shot has a reaction (eyes, mouth, sweat) that is visible at phone size.
- [ ] Captions ≤ 5 words, ≤ 3 lines, never over the face, inside 9:16 platform-safe area.
- [ ] The punch lands on a cut with a silence beat before it.
- [ ] Loop test: the last frame cuts back to the first without a jarring jump (same room or a matching action).
- [ ] No recognisable characters, logos or copyrighted meme images; the situation is generic.

## Common mistakes

- Smooth, slow zooms. The accordion camera springs; slow zooms kill comic timing.
- Captions that explain the joke. State the feeling; let the picture be funny.
- Small heads. At phone size the face must be at least 25 % of frame width in reaction shots.
- Using real memes or audio from trends: copyright and originality risk; recreate the situation instead.
- Too many ideas in one short: one situation, one turn.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Captions overflow in 16:9 | Lower cap height to 64 px and wrap at 60 % width; the template's `punch()` wraps greedily to the frame width in both aspects. |
| Zoom crops the head | Lower the zoom target or move the focus point (`camFor` interpolates from the wide centre to the face as zoom rises). |
| Shots feel same-y | Alternate wide / close / POV; change angle or size on every cut. |
| Joke reads late | Move the reveal shot earlier by one beat and cut the shot before it by 0.3 s. |
| Mouth flaps on SFX | Generate the mouth track from the VO stem only. |

## Works with

- `story-architecture` (the turn), `retention-scriptwriting` (hook in the first 1 s), `kinetic-typography-style`, `youtube-publishing-kit`.
- `camera-direction-cinematics` for the push/pull vocabulary; `walk-cycle-character-motion` for walking shots.
- `character-design-consistency` for a recurring character; `voiceover-direction` if VO is used.
- `deterministic-canvas-engine`, `sound-design-mix`, `video-assembly-render`, `video-quality-review`.
- Family: `stickman-minimal-style`, `whiteboard-sketch-style`, `stickman-talking-host-style`, `stickman-survival-thriller-style`, `stickman-desktop-action-style`.

Example: `examples/alarm-snooze-short.md`.
