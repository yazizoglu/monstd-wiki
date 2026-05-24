---
title: Patch 0.24.0
tags: [patch-notes]
date: 2026-05
---

# Patch 0.24.0 — Economy Rebalance & Boss Inspect Panel

*May 2026*

---

## Highlights

- **Tower cost & upgrade rebalance** — wider cost spread between towers, lower upgrade multipliers across the board
- **Boss Inspect Panel** — tapping a boss now shows active skill, live HP bar, and trait panel
- **Free skins now equippable** — Common-tier skins with price 0 are auto-unlocked for all players

---

## Balance

### Tower Costs

Build costs have been updated to create a clearer early-game ramp. Arrow Tower remains the cheapest entry point; Lightning Tower is now a deliberate late investment.

| Tower | Old Cost | New Cost |
|---|---|---|
| Arrow Tower | 85g | **60g** |
| Poison Tower | 80g | **100g** |
| Frost Tower | 90g | **130g** |
| Fire Tower | 110g | **165g** |
| Lightning Tower | 120g | **220g** |

### Upgrade Cost Multipliers

Upgrade costs now use lower multipliers anchored to the build cost. Full tables in each tower page.

| Tower | L2 | L3 | L4 | L5 |
|---|---|---|---|---|
| Arrow | 48g | 84g | 132g | 180g |
| Poison | 90g | 150g | 250g | 350g |
| Frost | 104g | 169g | 260g | 364g |
| Fire | 132g | 214g | 330g | 462g |
| Lightning | 176g | 286g | 440g | 616g |

### Starting Gold

| Difficulty | Old | New |
|---|---|---|
| Easy | 250g | **130g** |
| Normal | 160g | **115g** |
| Hard | 140g | **95g** |

### Poison Tower Base Stats

- Base damage: 22 → **36**
- L1 fire rate unchanged (1.1/s)

### Fire Tower Base Fire Rate

- L1 fire rate: 0.7/s → **0.85/s** (higher cadence, lower average burst window)

### Voltaic Pylon (Lightning Path B) — Executioner

The "3× damage" executioner mechanic is now live in code. Trigger: target HP < 25% of max HP → **2.5× damage multiplier** applied. The description has been corrected from "3×" to "2.5×" to match the implementation.

---

## UI & QoL

### Boss Inspect Panel

Tapping a boss enemy now opens an expanded inspect panel alongside the existing trait/resistance display:

- **Live HP bar** — color-coded green → yellow → red as HP falls
- **Active skill row** — shows which boss skill is currently active (Invulnerability, Stone Skin, Soul Drain, etc.) with icon and short description; shows "Standby" when no skill is active
- Panel auto-refreshes while open; closes on tap outside

### Free Skins

Common-tier skins with a build cost of 0 gold (Jade, Amethyst, Obsidian, Copper, Toxic) are now treated as automatically owned for all players. The "ÜCRETSİZ / Free" label has been removed; these skins now show the standard Equip button directly.

---

## Internal

- `SkinManager.isOwned()` — price-0 skins now return `true` without UserDefaults lookup
- `EnemyInspectNode` — added `hpBarFill`, `skillIconLbl`, `skillTextLbl` live-refresh targets; `refreshHP()` and `updateSkillDisplay()` called each frame while panel is open
- `EnemyNode.activeSkillDisplay` — new computed property returning `(icon, text, color)?` for the highest-priority active boss skill
- `TowerForgePanel.buildCard()` — removed dead `price == 0` branch; free skins now fall through to the owned equip path
