# Dustwalker - Technical Design Document

## Engine & Tools
- **Engine**: Unreal Engine 5.4 (Blueprint + optional C++)
- **Tools**: Lumen, World Partition, Nanite, Quixel Megascans
- **Platform**: PC (Windows), scalable to Steam Deck

---

## High-Level Architecture
- **Modular Systems** for easy iteration:
  - World Generator
  - Storm Timer System
  - Loot + Inventory System
  - Base Builder
  - Player Character Controller

---

## Systems Breakdown

### 1. Procedural World Generation
- **Tech**: World Partition with Blueprint spawning
- Ruins and POIs randomly placed in a grid radius from base
- Use Data Tables for spawn weights, prefab variations

### 2. Storm System
- Global timer counts down (in minutes)
- Visual and audio intensity increases as storm nears
- Player dies or returns to base before time expires

### 3. Player Controller
- Third-person blueprint character
- Components:
  - Movement & traversal (sprint, jump, climb)
  - Tool slots (grappling hook, echo-locator, scanner)
  - Contextual interaction component

### 4. Base Building
- Persistent world actors saved with `SaveGame` system
- Drag/drop interface for placing modules (storage, terminals)
- Upgrade tiers require certain relics

### 5. Inventory System
- Lightweight inventory with weight cap
- Drag/drop UI using UMG
- Items include:
  - Relics (lore + upgrade currency)
  - Scrap (crafting)
  - Tools (temporary or permanent unlocks)

### 6. Save System
- Persistent base + unlocked tools via `USaveGame` object
- Per-run data reset except for flagged "core progress"

---

## Development Milestones

### Pre-Alpha (3–6 weeks)
- Core systems functional: storm timer, basic ruins, base, movement
- Procedural ruin spawning with placeholder meshes

### Alpha (6–12 weeks)
- Visual polish (Lumen, post-process)
- Implement tool unlocks + inventory
- UI and base upgrades

### Beta (3 months+)
- Full loop balance
- Lore system (data pads, terminals)
- Steam integration, controller support

---

## Code & Folder Structure (suggested)
