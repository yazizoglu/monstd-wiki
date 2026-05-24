---
title: Daily Challenge
tags: [daily, modes, guides]
description: A new map and modifier combination every day. One attempt per day — your final score is compared on the global leaderboard.
---

# Daily Challenge

Every day at midnight a new challenge is generated — a random map from your unlocked pool, one restriction that changes the rules, and one bonus that compensates. Everyone sees the same combination. One attempt, one score, one leaderboard.

---

## Overview

| Property | Value |
|---|---|
| Resets | Daily at midnight (local time) |
| Attempts | One per day — score saved on completion or defeat |
| Map | Random from your unlocked maps, same for all players |
| Modifiers | 1 restriction + 1 bonus, generated from the daily seed |
| Economy Base | 95g starting gold (modifier may change this) |
| Score | Kills × wave weight + remaining lives × 150 |
| Leaderboard | Global Game Center ranking (`mons_daily_challenge`) |

---

## Map Selection

The daily map is drawn from your **unlocked and completed campaign levels**. As you advance through islands your eligible pool grows — a player who has only cleared Cursed Wilds will face different maps than one who has completed all three islands.

- If no maps are unlocked yet, the challenge defaults to **cw1**.
- The same seed is used by every player worldwide, so the map (and modifiers) are identical for everyone who has the same pool.

---

## Modifiers

Each day has exactly **two modifiers** — one restriction and one bonus — drawn from the same daily seed.

The system ensures the bonus is never wasted by the restriction: a damage buff for a tower type that is banned that day will not appear.

### Restrictions

| Label | Effect |
|---|---|
| NO LIGHTNING | Lightning towers cannot be built |
| FIRE ONLY | Only Fire towers can be built |
| ARROW ONLY | Only Arrow towers can be built |
| ICE ONLY | Only Frost (Magic) towers can be built |
| POISON ONLY | Only Poison towers can be built |
| NO WAVE GOLD | Wave-clear gold bonus is 0 |
| 50G START | Starting gold reduced to 50 |
| ELITE BOSSES | Boss HP ×1.5, boss speed ×1.25 |
| FAST FOES | All enemies move 20% faster |
| TOUGH FOES | All enemies have 25% more HP |

### Bonuses

| Label | Effect |
|---|---|
| +300G START | Starting gold set to 300 |
| WAVE GOLD ×2 | Wave-clear gold bonus doubled |
| ICE DMG ×2 | Frost tower damage doubled |
| FIRE DMG ×2 | Fire tower damage doubled |
| ARROW SPD ×2 | Arrow tower fire rate doubled |
| HALF PRICE | All tower build costs halved |

### Compatibility Rules

The following pairs are guaranteed not to appear together:

| Restriction | Blocked bonus |
|---|---|
| ICE ONLY, FIRE ONLY, ARROW ONLY, POISON ONLY | ICE DMG ×2 (if Frost is banned) |
| ICE ONLY, ARROW ONLY, POISON ONLY, LIGHTNING disabled | FIRE DMG ×2 (if Fire is banned) |
| FIRE ONLY, ICE ONLY, POISON ONLY, LIGHTNING disabled | ARROW SPD ×2 (if Arrow is banned) |

---

## Score Formula

Your score is calculated at the end of the run — win or lose:

```
finalScore = killScore + (remainingLives × 150)
```

**Kill score:** Each enemy kill adds `enemy.reward × 10`. Stronger enemies and bosses carry higher reward values, so difficult waves contribute more to the score even at the same wave number.

**Lives bonus:** Every life you have at the end adds a flat +150 to the final score. A clean run (no leaks) significantly outscores a sloppy win on the same map.

---

## Leaderboard

Scores are submitted to the global Game Center leaderboard `mons_daily_challenge`. The leaderboard is shared across all players globally — rankings reset naturally as the challenge changes each day.

You can view the leaderboard from the game-over/victory overlay after completing a Daily Challenge.

**Yesterday's Top Builds:** The Daily Challenge panel shows a browseable grid of the previous day's top 10 scorers — minimap thumbnails with each player's tower layout, name, and score.

---

## Strategy Notes

- **Tower restrictions are the core puzzle.** FIRE ONLY or ARROW ONLY days require adapting your entire build around one tower's upgrade paths. Lean into the restricted tower's strengths rather than trying to fill all roles.
- **The bonus is usually calibrated to match the restriction.** ARROW SPD ×2 on an ARROW ONLY day effectively doubles your total DPS — use it aggressively.
- **50G START days require immediate income management.** You start below the cost of most towers; build an Arrow Tower first if allowed, then sell enemies into the Poison Tower range.
- **ELITE BOSSES stacks multiplicatively with TOUGH FOES** if both happen to appear. This combination is rare but the hardest modifier pair in the game.
- **Lives matter more in daily than campaign.** The ×150 life bonus means protecting every life is worth real leaderboard points — don't sacrifice lives for gold early.
- **HALF PRICE days favor aggressive multi-tower builds.** With costs halved, you can field twice as many towers by mid-game — spread coverage early instead of rushing upgrades.

---

## Frequently Asked Questions

**Can I replay a daily challenge to improve my score?**
No. Each player gets one attempt per calendar day. Your score is saved on completion or defeat and cannot be improved until the next challenge.

**What happens if I lose (lives reach 0)?**
Your score at the point of defeat is still calculated and submitted — kills count, but you earn no lives bonus. Finishing even a partial run is worth doing for leaderboard placement.

**Does the challenge update at midnight in my timezone?**
Yes — the seed is based on the local calendar date, so the challenge changes at midnight local time.

**My pool has only one map — will I see the same map repeatedly?**
If you have only one eligible map, every challenge will use it. Unlock more campaign levels to expand your daily pool and see more variety.
