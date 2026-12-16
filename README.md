# Stickman Meme Shorts

> Big-head meme characters, 2.5D push/pull camera, fast cuts and punchline timing for Shorts.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Stickman and character styles). Version 1.2.0.

Produces vertical-first relatable comedy Shorts with stick figures: a big expressive head on a thin stick body, a layered little world, fast cuts every 0.8–1.6 s, an accordion camera that pushes in and springs back on reactions, POV inserts, time cards, and punch captions in thick outlined letters. Ships a runnable deterministic Canvas2D scene (9:16 first, 16:9 too) with spring zoom camera, shot list export, caption wrap and safe zones, a shot-dwell checker and a mouth-envelope script for talking characters, plus variations (night kitchen, office, pastel, neon, black-and-white newspaper). Use when the user asks for "meme shorts", "relatable stickman shorts", "stick figure comedy for TikTok/Reels/Shorts", "POV memes animated", "me at 3 AM type video", "funny stickman short", or "relatable animation channel".

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/stickman-meme-shorts-style.git ~/.claude/skills/stickman-meme-shorts-style
```

Project-only install: clone into `<your-project>/.claude/skills/stickman-meme-shorts-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `stickman-meme-shorts-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the stickman-meme-shorts-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  alarm-snooze-short.md
references/
  camera-and-cuts.md
  stick-rig.md
scripts/
  check_shot_dwell.py
  mouth_envelope.py
templates/
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
