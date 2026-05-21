---
title: Patch 0.23.0
tags: [patch-notes]
date: 2026-05
---

# Patch 0.23.0 — Endless Mode, Rune Pip Arc & Daily Top Builds

*May 2026*

---

## Highlights

- **Endless Mode** documented end-to-end — infinite-wave survival across three maps with full HP, speed, and economy scaling formulas
- **Rune Pip Arc** replaces the old star icons under towers as the level indicator
- **Yesterday's Top Builds** — a new browseable grid of the previous day's top 10 Daily Challenge scorers

---

## Endless Mode

Endless Mode now has a dedicated wiki page: see [[Endless Mode]]. Key facts:

- **Unlock:** clearing the full Cursed Wilds island (cw1–cw4) — not just [[Level 1|Cursed Wilds]] proper
- **3 maps available immediately on unlock** — no further per-map gating
- **No difficulty selector** — Normal economy (tower costs, starting gold) is fixed
- **Waves 1–25** replay the campaign sequence; **wave 26+** switches to procedural scaling
- **HP** compounds at +6% / +4% / +2.5% per wave across three stages (W26–50 / W51–75 / W76+)
- **Speed** rises +5% per 10 waves past W25, capped at ×1.50 (W125)
- **Wave-bonus gold** rises +15% per 10 waves past W25 (no cap)
- **Bosses** every 5 waves from W26, **mega-bosses** every 10 waves — rotation pool varies by map
- **High scores** saved per map

Full reference table and formulas live on the [[Endless Mode]] page; the internal scaling sheet is in [[internal/economy/Progression Scaling Notes|Progression Scaling Notes]].

---

## Visual

### Rune Pip Arc

The old ★ star icons that appeared beneath upgraded towers have been replaced by the **Rune Pip Arc** — four torch-orange glowing circles arranged in a shallow arc beneath the tower base. Unlit pips are rendered as dim gray circles.

| Level | Lit Pips |
|---|---|
| 1 | 0 |
| 2 | 1 lit |
| 3 | 2 lit |
| 4 | 3 lit |
| 5 | 4 lit |

The arc reads at a glance during dense fights and matches the dark gold / ancient-rune visual language used across the rest of the UI.

---

## Daily Challenge

### Yesterday's Top Builds

A new **"Yesterday's Top Builds →"** link now appears at the bottom of the Daily Challenge panel. Tapping it opens a **5×2 grid** showing the top 10 scorers from the previous day's challenge as **minimap thumbnails** — each tile shows the player's tower layout, name, and score.

The feature is purely browseable — there is no copy/import button. It is intended to surface placement ideas and remind players that the leaderboard is a community of builds, not just numbers.

---

## Internal

- `EndlessSpawner.hpMultiplier(forWave:)` — three-stage compounding curve documented in [[Endless Mode]]
- `EndlessSpawner.speedMultiplier(forWave:)` — capped at 1.50, increment per 10 waves
- `EndlessSpawner.waveBonusMultiplier(forWave:)` — uncapped, +15% per 10 waves
- `TowerNode.runePipArc` — replaces `TowerNode.starIcons`; node count fixed at 4, color `#FFA64C` lit / `#666666` unlit
- `DailyChallengePanel.topBuildsButton` — opens `TopBuildsGridScene` (5×2 layout, minimap snapshots fetched from yesterday's leaderboard)
