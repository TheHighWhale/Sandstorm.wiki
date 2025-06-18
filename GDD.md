# Dustwalker - Game Design Document

## Overview
**Dustwalker** is a third-person roguelike survival game set in a desolate desert wasteland. The player scavenges procedurally generated ruins before a deadly sandstorm resets the world. Between runs, the player returns to a persistent base to upgrade gear and uncover the world’s mystery.

---

## Core Pillars
- **Tight Loop**: Time-limited exploration under pressure from a global sandstorm.
- **Replayability**: Procedural ruins and randomized loot ensure variation.
- **Progression**: Unlock permanent upgrades and base-building options.
- **Atmosphere**: Immersive desert with minimal HUD, reactive audio, and dynamic lighting.

---

## Core Gameplay Loop
1. **Start in home base**: Equip tools and choose direction.
2. **Explore**: Navigate procedurally placed ruins and structures.
3. **Scavenge**: Collect materials, energy cores, lore fragments.
4. **Escape**: Return to base or get caught in the storm (reset).
5. **Upgrade**: Use salvaged material to build/upgrade gear, extend time window, etc.

---

## Player Abilities
- Sprint / vault / limited climbing
- Grappling hook (mid-game unlock)
- Echo-locator: Sonar pulse revealing layout briefly
- Resource scanner
- Limited weapon use (non-combat focused)

---

## Pickup Items
- Limited ammunition
- Scraps for upgrades
- Lore items, e.g. datapads etc.
- Water
- Food

---

## Progression
- Unlock new traversal tools
- Upgrade storm resistance (extend time in field)
- Expand home base: energy cores, storage, auto-sorters, terminals
- Lore revealed via relics and data pads

---

## Visual Style
- Stylized realism with minimal UI
- Warm, high-contrast tones with dynamic shadows
- Ancient tech ruins meet post-apocalyptic scavenger gear

---

## Audio Design
- Environmental wind, crunching sand, low ambient drones
- Echo-locator pulses and relic pickups have musical tones
- Sudden silence when storm nears, then thunderous wave

---

## Monetization
- Premium one-time purchase
- Potential cosmetic DLC or bonus environments later

---

## Enemies & Hazards

### Enemy Types
- **Scavengers**: Other survivors — aggressive or opportunistic AI with limited gear
- **Dustlurkers**: Creatures adapted to the storm; only appear near storm threshold
- **Automated Guardians**: Defense systems in tech ruins; predictable patterns

### Environmental Hazards
- Collapsing ruins
- Shifting sand pits (player sink + slow)
- Radiation zones (later-game hazard)

---

## Victory & Failure Conditions

- **Soft Win State**: Upgrade all base facilities and unlock the storm neutralizer project
- **Run Failure**:
  - Caught in storm: lose all run items, return to base with partial XP
  - Killed by enemies: respawn at base with same consequences

- **Game Over**: Only possible through intentional “Hardcore Mode” toggle

---

## Replayability & Unlocks

- **Procedural Environments**: Different ruin layouts, loot, and biomes (later)
- **Unlock System**:
  - Find blueprints to permanently unlock new tools
  - Story fragments/lore expand player knowledge
- **Meta Progression**:
  - Storm resistance level
  - Gadget tiers and crafting options

---

## UI Overview

### In-Run HUD
- Timer until storm hits
- Compass / direction
- Minimal health + stamina bars
- Water/scrap counter

### Base UI
- Upgrade panels (hydro-farm, scanner, etc.)
- Gear crafting menus
- Lore terminal (for logs and world-building)

### Game Over Screen
- Loot summary
- Time survived
- “Storm Threat Level” bar

---

## Stretch Goals

- **Storm Vehicle**: Deployable sand-skiff or drone for longer-range runs
- **AI Companion**: Pet drone or scavenger ally with unique passive bonus
- **Factions**: Rival camps that compete for ruins and dynamically shift control
- **Leaderboard**: Optional run stats — survival time, loot recovered, ruins explored
