🧭 Phase 0: Planning & Setup (Week 0–1)
Goal: Establish the foundation.

 Finalize GDD and TDD (done ✅)

 Create GitHub repo + project documentation structure

 Set up a blank UE5 project (Third-Person Template)

 Define core folders (Blueprints, Systems, UI, etc.)

 Import basic placeholder assets (free packs or Quixel)

🔨 Phase 1: Core Loop Prototype (Week 1–3)
Goal: Make the basic “run-return-upgrade” loop functional.

 Implement player movement: sprint, jump, basic collision

 Add global storm timer + UI bar

 Create a test ruin blueprint with 1–2 loot points

 Make the run end when time expires or player returns to base

 Allow return to base with collected resources

 Save simple upgrade data using UE SaveGame

🧪 Deliverable: A loop where the player explores, grabs loot, and returns before the storm.

🧱 Phase 2: Procedural Environment & Storm VFX (Week 4–6)
Goal: Make exploration varied and visually intense.

 Build simple PCG system or BP spawning grid for ruins

 Add storm VFX (Niagara fog, wind, dust, audio layers)

 Implement gradual visibility/fx changes as time runs out

 Optimize world performance with World Partition/Nanite

🧪 Deliverable: Playable loop with multiple ruins and dynamic storm pressure.

🧰 Phase 3: Tools, Loot & Inventory (Week 6–8)
Goal: Add player progression + collection systems.

 Implement a basic inventory system (drag/drop optional)

 Create 2–3 resource types: scrap, water, cores

 Add first tool: Echo Locator (pulse reveal + cooldown)

 Add interactables: loot crate, water barrel, relics

 Tie tools to upgrades from previous run

🧪 Deliverable: Scavenging feels rewarding and upgrades matter.

⚔️ Phase 4: Enemies & Hazards (Week 9–11)
Goal: Introduce challenge and risk.

 Add simple AI (Behavior Trees): patrol, chase, flee

 Add one enemy type (Scavenger or Guardian)

 Add basic combat or avoidance system (optional weapon or stealth)

 Introduce hazards: sand pits or crumble traps

🧪 Deliverable: Player must survive more than just the storm.

🏗️ Phase 5: Base Systems & Lore (Week 12–14)
Goal: Expand the persistent base and reward progression.

 Build base upgrade UI (simple tiered system)

 Add crafting or facility upgrades: scanner, hydroponics

 Add lore terminal with collectible logs

 Persist upgrades across runs using SaveGame

🧪 Deliverable: A persistent “home” that grows with the player.

🎮 Phase 6: UI Polish & Feedback (Week 15–17)
Goal: Improve presentation and player experience.

 Add run-end screen: time survived, loot gained

 Polish HUD elements: compass, inventory quick view

 Add audio feedback for pickups, danger, upgrades

 Add visual cues (e.g. sand blowing faster as storm nears)

🧪 Deliverable: The game feels immersive and reactive.

🚀 Phase 7: Playtesting & Balancing (Week 18+)
Goal: Fine-tune pacing, difficulty, and polish.

 Playtest internally

 Balance run length vs. upgrade pace

 Optimize performance (especially storm FX, AI)

 Add quality-of-life tweaks based on feedback

🌟 Optional: Stretch Features (Post-Core MVP)
Add new biomes (canyons, tech vaults)

Factions or rival NPC scavengers

Storm vehicle or drone assistant

Procedural lore/story generation