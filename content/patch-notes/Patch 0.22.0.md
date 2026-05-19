---
title: Patch 0.22.0
tags: [patch-notes]
date: 2026-05
---

# Patch 0.22.0 — Skeleton Warrior, Upgrade Preview & Tutorial Overhaul

*May 2026*

---

## Highlights

- **Skeleton Warrior** — new boss enemy on Map 3 Wave 15, replacing Vampire
- **Upgrade range preview** — selecting a tower now shows a green ring and stat deltas for the next upgrade level
- **Lightning chain fall-off** — each bounce now deals 30% less damage than the previous one
- **Tutorial overhaul** — transparent overlays, repositioned Skip button, fix for invisible stat preview, cleaner wave-start animation

---

## New Enemy

### Skeleton Warrior (Map 3 · Wave 15 Boss)

A heavily armored undead warrior that resists both physical damage and poison. Slower than the Vampire it replaced, but far more durable.

| Stat | Value |
|---|---|
| HP | 2800 |
| Speed | 46 |
| Armor | 30% |
| Reward | 88 gold |
| Traits | Armor Plated, Poison Resist |

**Strategy:** Lightning Tower is the most effective counter — armor reduction on Path A bypasses the 30% armor reduction. Avoid Poison Tower entirely (poison immunity). Arrow and Fire towers can work at high upgrade levels but require a packed lineup.

See [[Bosses/Skeleton Warrior]] for full details.

---

## Gameplay

### Upgrade Range Preview

When you select an upgradeable tower, a **green pulsing ring** now appears showing the range you'll gain after upgrading. The tower menu panel also shows stat deltas for any stats that change:

- `⚔ 60 → 90` — damage increase
- `◎ 120 → 130` — range increase  
- `⚡ 1.0 → 1.15` — fire rate increase

Only stats that actually change are shown. The preview is hidden for Level 2 towers (branch not yet chosen) and Level 5 towers (already maxed).

### Lightning Chain Damage Fall-off

Each chain bounce now deals **30% less damage** than the previous hit:

- 1st target: 100% damage
- 2nd target: 70% damage
- 3rd target: 49% damage (if applicable)

This keeps Lightning Tower effective against groups while preventing it from dealing identical damage to every enemy in the chain.

---

## Tutorial

Multiple quality-of-life fixes to the new-player tutorial:

- **Stat preview panel** — was invisible during the "hold to inspect" step due to an alpha animation timing bug; now displays correctly
- **Transparent overlays** — tutorial balloon backgrounds are now fully transparent; the map remains visible behind all instruction frames
- **Wave horn animation** — the expanding yellow ring around the Start Wave button replaced with a gentle fade pulse (less visually harsh)
- **Skip button** — moved below the gold counter to avoid overlap; pressing Skip now also closes any open tower selection panel
- **Skip button text** — tutorial upgrade step now reads "tap Skip to start" instead of "just start the wave"
- **Annotation labels** — "hold to inspect" step annotations repositioned inside the spotlight area (were previously off-screen on smaller devices)

---

## Internal

- Sprite direction assets for Ice Golem, Lizardman, Rat King, and Vampire: `_right_*` files renamed to `_back_*` (these enemies mirror the left-facing sprite for all non-left directions — there are no unique right-facing frames)
- Flying Demon sprite assets removed (enemy no longer in the game)
- `TowerNode`: added `upgradePreview()`, `showUpgradeRangePreview()`, `hideUpgradeRangePreview()`
- `GameScene.showStatPreview`: fixed alpha=1 path when tutorial is active and scene is about to be paused
