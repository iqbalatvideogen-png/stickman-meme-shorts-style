# Camera and cuts for stick-figure meme shorts

## The accordion camera

Each shot defines `z: [from, to]` and a focus mode. On the shot's first frame the camera starts at `from` and reaches `to` through a damped spring:

```js
z = from + (to - from) * spring(t - shot.t0, 10, 6.5)   // overshoot ≈ 6 %, settle ≈ 0.45 s
```

Push-ins (`to > from`) hit hard and wobble once — that wobble is the comic accent. Pull-outs (`to < from`) on the following wide shot reset the space. Alternate them: in, out, in, further in. The camera never drifts slowly for a whole shot except in POV (1 % seeded sine drift, 0.4 Hz).

| Mode | Focus point | Typical z | Use |
|---|---|---|---|
| `wide` | room centre | 1.0 → 1.12 | establish, reset, punch reveal |
| `track` | between figure and centre | 1.15 hold | walking, following |
| `face` | head, eased in as zoom rises | 1.0 → 1.55 | reaction |
| `eyes` | slightly above head centre | 2.3 → 2.6 | extreme close-up, realisation |
| `pov` | object | 1.08 → 1.0 | what the character sees |
| `card` | none | 1 | time card / title card |

## Cut grammar

1. Cut on action: door starts opening in shot A, finishes in shot B.
2. Change size or angle on every cut (wide → face → pov → face-tighter). Two consecutive shots with the same size read as a jump cut.
3. Reaction shots come after reveals, never before.
4. The punch is a cut, often to a wide: the context reveal ("DINNER.") is funnier as a new picture.
5. Repetition is a joke device: repeat a shot with a small change (same POV, now with a "STOP." note) and a tighter zoom.

## Dwell targets

| Shot type | Length |
|---|---|
| establish | 1.2–1.6 s |
| action | 0.9–1.3 s |
| reaction | 0.8–1.2 s |
| POV | 0.9–1.1 s |
| time card | 0.9–1.1 s |
| punch / end | 1.2–1.6 s |

`python3 scripts/check_shot_dwell.py storyboard/shots.json --max 2.0 --min 0.5` enforces the range. The scene exports its own list as `window.__scene.shots` (`{id, t0, t1, cap, z, c}`), so you can check the built scene directly.

## Caption placement by shot

- `wide`, `track`, `card`: top third (y ≈ 300 in 9:16, 150 in 16:9).
- `face`, `eyes`: low (y ≈ 1450 in 9:16, 915 in 16:9) so the face is clear.
- `pov`: top, because the object usually sits mid-frame.
- Never put two caption blocks on screen at once.

## Sound on the cut

Every cut gets a sound event within 2 frames: a whoosh on push-ins, a room tone change on location changes, silence before the punch. Event list lives in `__scene.events`; `sound-design-mix` turns it into the SFX stem.
