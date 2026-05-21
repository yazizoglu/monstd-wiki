---
title: Progression Scaling Notes
tags: [internal, economy]
---

# Progression Scaling Notes

How enemy stats and difficulty scale across levels and difficulty settings.

---

## Level-to-Level Scaling

Each level is a discrete step, not a gradient. Scaling happens at level transitions, not wave-by-wave.

| Level | HP Multiplier | Speed Multiplier | Resistance Depth |
|---|---|---|---|
| Level 1 | 1.0× | 1.0× | 0–1 resistances |
| Level 2 | 1.4× | 1.15× | 1–2 resistances |
| Level 3 | 1.9× | 1.3× | 2–3 resistances |

---

## Difficulty Scaling

Applied on top of the level's base stats.

| Difficulty | HP | Speed | Economy |
|---|---|---|---|
| Easy | −20% | −10% | +20% gold income |
| Normal | 1.0× | 1.0× | Standard |
| Hard | +40% | +20% | −10% gold income |

**Cap:** Hard HP is capped at +40% over Normal (never more than 1.4× Normal HP). Avoid attrition gameplay.

---

## Wave-Within-Level Scaling

Within a level, enemy stats scale linearly from wave 1 to wave 25.

| Wave Range | HP vs Level Baseline |
|---|---|
| 1–5 | 70–85% |
| 6–10 | 85–100% |
| 11–15 | 100–115% |
| 16–20 | 115–130% |
| 21–24 | 130–145% |
| 25 (Boss) | Boss stats — not linear |

---

## Boss Scaling

Bosses are hand-tuned, not formula-scaled. Target:
- Final boss HP: ~8–12× a mid-tier standard enemy at the same level
- Final boss should require 60–80% of the player's max DPS to kill before the path ends
- Mini-bosses: ~3–5× standard enemy HP; no unique mechanics beyond health

---

## Endless Mode Scaling

After wave 25, Endless Mode continues with three compounding HP stages and a parallel speed/economy curve. See [[Endless Mode]] for the player-facing reference.

### HP Scaling (Source-of-Truth Formula)

| Wave Range | HP Multiplier | Per-Wave Compounding |
|---|---|---|
| 1–25 | ×1.0 | Campaign baseline |
| 26–50 | `pow(1.06, wave − 25)` | +6%/wave |
| 51–75 | `stage50 × pow(1.04, wave − 50)` | +4%/wave |
| 76+ | `stage75 × pow(1.025, wave − 75)` | +2.5%/wave |

Constants:
- `stage50 = pow(1.06, 25) ≈ 4.292`
- `stage75 = stage50 × pow(1.04, 25) ≈ 11.467`

Reference points: W30 ≈1.34×, W40 ≈2.40×, W50 ≈4.29×, W60 ≈6.33×, W75 ≈11.44×, W100 ≈18.4×, W125 ≈27.2×.

### Speed Scaling

`min(1.50, 1.0 + (wave − 25) / 10.0 × 0.05)` — +5% per 10 waves past W25, hard-capped at ×1.50 (reached at W125).

### Economy Scaling (Wave Bonus)

`1.0 + (wave − 25) / 10.0 × 0.15` — +15% per 10 waves past W25, applied to the end-of-wave gold bonus only. No cap.

### Mode Configuration

- No difficulty selector — Normal economy (tower costs, starting gold) always
- All 3 maps unlock together once the Cursed Wilds **island** (cw1–cw4) is cleared
- Bosses spawn every 5 waves from W26; every 10th wave is a mega-boss (separate rotation pool)

Leaderboard scores in Endless Mode are the primary competitive metric. High scores are saved per map.
