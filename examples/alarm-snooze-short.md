# Worked example: "Five more minutes" (16 s, 9:16)

Hypothetical short. No facts are claimed; every caption is the character's inner voice.

## Beat sheet

| # | id | t0–t1 | Camera (z) | Picture | Caption | SFX |
|---|---|---|---|---|---|---|
| 1 | wide | 0.0–1.4 | wide 1 → 1.1 | dark bedroom, phone glowing on the nightstand | ME AT 7:00: | alarm beeps |
| 2 | face | 1.4–2.4 | face 1 → 1.6 | one eye opens, squint | "JUST 5 MORE" | whoosh-in |
| 3 | pov | 2.4–3.4 | pov 1.08 → 1 | thumb presses SNOOZE (hand only) | — | soft tap |
| 4 | wide | 3.4–4.4 | wide 1.5 → 1 | rolls over, blanket over head | — | blanket rustle |
| 5 | card | 4.4–5.4 | card | yellow card | 5 MINUTES LATER | page flip |
| 6 | face | 5.4–6.4 | face 1 → 1.6 | eye opens, slightly less squint | "OK 5 MORE" | alarm, whoosh-in |
| 7 | pov | 6.4–7.4 | pov | snooze again, thumb faster | — | tap |
| 8 | card | 7.4–8.4 | card | yellow card | 40 MINUTES LATER | page flip |
| 9 | eyes | 8.4–9.6 | eyes 2.3 → 2.6 | both eyes snap wide, pupils tiny | — | silence 0.4 s, then bass drop |
| 10 | wide | 9.6–11.2 | wide 1.7 → 1.05 | figure already dressed, running through the door, toast in mouth (gait run) | ZERO MINUTES. | fast steps, door slam |
| 11 | tag | 11.2–12.6 | face 1 → 1.4 | outside: it is Saturday (calendar on the wall shows a big SAT) | …SATURDAY. | crickets |

Punch at 9.6 s (≈ 76 % of 12.6 s). Run `check_shot_dwell.py --max 2.0`: longest shot 1.6 s, OK.

## Production notes

- Running shot uses `gait(phase, {run: 1, stride: 1.5})` with phase from distance so feet do not skate (`walk-cycle-character-motion`).
- The thumb in POV shots is a capsule shape with a nail line; the hand enters from the bottom edge.
- The tag shot repeats the "face" composition of shot 2 on purpose (bookend), then cuts back to shot 1 on loop.
- Variation: Pastel bedroom palette for a morning feel; accent `#FF5D8F` only on "ZERO MINUTES."
