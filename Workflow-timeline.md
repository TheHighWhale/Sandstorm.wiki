# Dustwalker – Solo Dev Workflow (Unreal Engine 5)

This page outlines a realistic, phase-based development workflow for *Dustwalker*, designed for a solo developer using Unreal Engine 5.

---

## 🧭 Phase 0: Planning & Setup (Week 0–1)

**Goal**: Establish the foundation.

- [ x ] Finalize GDD and TDD
- [ ] Create GitHub repo + wiki/documentation structure
- [ ] Set up blank UE5 project (Third-Person Template)
- [ ] Define project folder structure (Blueprints, Systems, UI, etc.)
- [ ] Import placeholder assets (e.g. Quixel Megascans, free packs)

---

## 🔨 Phase 1: Core Loop Prototype (Week 1–3)

**Goal**: Make the basic “run-return-upgrade” loop functional.

- [ ] Implement player movement (sprint, jump, collisions)
- [ ] Add global storm timer with basic UI
- [ ] Create one test ruin with loot points
- [ ] Detect storm timeout or player return to base
- [ ] Allow simple upgrades using a `SaveGame` system

**✅ Milestone**: A working run/return loop with collectible resources.

---

## 🧱 Phase 2: Procedural Environment & Storm VFX (Week 4–6)

**Goal**: Make exploration varied and visually intense.

- [ ] Build simple procedural ruin placement using Blueprints
- [ ] Integrate storm VFX (Niagara fog, dust, sound)
- [ ] Time-based storm intensification (visibility, audio)
- [ ] Optimize with World Partition & Nanite

**✅ Milestone**: Dynamic map and storm intensity that pressures exploration.

---

## 🧰 Phase 3: Tools, Loot & Inventory (Week 6–8)

**Goal**: Add player progression and resource gathering.

- [ ] Implement a basic inventory system
- [ ] Create loot types: Scrap, Water, Cores, Relics
- [ ] Add first tool: Echo Locator (pulse-based scanner)
- [ ] Place interactables (loot containers, barrels, relics)
- [ ] Link upgrades/tools to player progress

**✅ Milestone**: Player gathers resources and upgrades tools between runs.

---

## ⚔️ Phase 4: Enemies & Hazards (Week 9–11)

**Goal**: Introduce threats and encourage cautious exploration.

- [ ] Implement simple AI using Behavior Trees (patrol, chase)
- [ ] Add first enemy: Scavenger or Guardian
- [ ] Add basic defense/combat or stealth system
- [ ] Create hazards: sand pits, collapsing floors, heat zones

**✅ Milestone**: Players face risk beyond just the storm timer.

---

## 🏗️ Phase 5: Base Systems & Lore (Week 12–14)

**Goal**: Make the home base persistent and meaningful.

- [ ] Build base upgrade UI (tiers or modules)
- [ ] Enable crafting/upgrade options (scanner, hydro-farm, storage)
- [ ] Add lore collection via data pads or relics
- [ ] Save/load upgrades using `SaveGame`

**✅ Milestone**: Player grows their base and uncovers world history.

---

## 🎮 Phase 6: UI Polish & Feedback (Week 15–17)

**Goal**: Improve clarity, immersion, and responsiveness.

- [ ] Add end-of-run summary (loot, time, XP)
- [ ] Polish HUD: timer bar, compass, quick inventory
- [ ] Add sound feedback for pickups and danger
- [ ] Animate storm progression with camera shake, wind visuals

**✅ Milestone**: The game feels polished and responsive.

---

## 🚀 Phase 7: Playtesting & Balancing (Week 18+)

**Goal**: Finalize the core experience and smooth the rough edges.

- [ ] Playtest with external players (if possible)
- [ ] Balance loot rarity, storm timer, and upgrade pacing
- [ ] Fix bugs, polish UI, and optimize visuals
- [ ] Add accessibility options (e.g., visual contrast, input remapping)

**✅ Milestone**: Game is content-complete and ready for demo or early access.

---

## 🌟 Stretch Features (Post-MVP)

Optional features to expand post-launch or after MVP completion:

- [ ] **Storm Vehicle** (sand-skiff or deployable drone)
- [ ] **AI Companion** (utility drone or scavenger dog)
- [ ] **Factions** with dynamic territory control
- [ ] **Leaderboards** for survival runs, loot scores
