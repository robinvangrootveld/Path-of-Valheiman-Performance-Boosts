<!-- POV_SLIDES_START -->


![What to Expect](https://raw.githubusercontent.com/robinvangrootveld/Path-of-Valheiman-Performance-Boosts/main/slide_01_what_to_expect.gif)

![Mod Application and Pillars](https://raw.githubusercontent.com/robinvangrootveld/Path-of-Valheiman-Performance-Boosts/main/slide_02_mod_application_and_pillars.gif)


---
<!-- POV_SLIDES_END -->

---

> **How This Mod Is Built**
> I manage and orchestrate the design of this mod using multiple tools, including AI tools.

# Path of Valheiman Performance Boosts

> **100% Pure Performance — Zero Gameplay Changes**
> Never alters Path of Valheiman's balance, skill trees, combat math, drop rates, recipes, or design. Works purely behind the scenes for smoother solo and multiplayer play, automatically scaling from 30fps Potato-esque laptops to 165fps Ferrari-esque desktops. Safe to add or remove at any time without affecting saves.

---

*(See the **Changelog** tab for full v2.3.7 release notes.)*

### Combat & First-Hit Smoothness

* **Main-Menu Warmup**
* *Problem:* Heavy combat, crafting, Equipment & Gem UI, Monolith, Halls, and menu systems normally set themselves up the first time you trigger them in-world, causing sharp first-hit and first-open hitches.
* *Solution:* Prepares those systems in the background on the title screen for crisper first fights and smoother first-time inventory opens.


* **Load-Time-Friendly Pre-Warming**
* *Problem:* Loading visuals and effects for Path of Valheiman's custom gear, summons, and enemies on first encounter causes sudden micro-stutters—while loading everything upfront drags out world load times.
* *Solution:* Automatically discovers Path of Valheiman's live weapons, summon staves, essences, bombs, and uniques, warming equipped and hotbar gear plus current-biome enemies, Monolith visuals, cold lightning/storm/infusion/sceptre effects, enemy status bars, and static equipment/gem icons in small calm-frame steps to protect load times.


* **Skip Unused Combat Checks**
* *Problem:* During combat, Path of Valheiman repeatedly checks rules for weapon types, classes, and passives your character isn't even using, adding steady CPU overhead on every swing and hit.
* *Solution:* Pauses checks for weapon types, classes, and passives outside your active build across solo and multiplayer play, updating automatically whenever you swap gear or respec.


* **Multi-Shot, Dual-Wield & AoE Efficiency**
* *Problem:* Multi-projectile volleys and dual-wield melee swings repeat identical weapon lookups during the same attack, and dense AoE fights or multi-chunk rock collapses can stack dozens of duplicate effects and mesh/health updates on a single frame.
* *Solution:* Reuses identical weapon lookups within multi-projectile volleys and dual-wield melee swings, batches rock collapse and AoE rock-hit updates cleanly without touching damage or ore drops, and caps stacked duplicate cosmetic hit effects in dense AoE fights.



### Blight Mist

* **Smoother Blight Entries & Storms**
* *Problem:* Pushing into a Blight Mist or triggering a Blight storm can build corruption rift shaders and storm particle effects on the spot, causing a sharp freeze right as the encounter kicks off.
* *Solution:* Prepares Blight corruption rift shaders and storm visuals in calm background steps so entering Blight Mists and fighting inside them feels much smoother.



### Smoother Endgame Halls

* **Distant-Room Visual Culling**
* *Problem:* In dense multi-room Halls, the game keeps drawing distant and wall-blocked rooms, lights, and ember effects all around the dungeon even when solid stone walls or sealed combat doors hide them from sight, causing heavy framerate drops during big fights.
* *Solution:* Follows actual room doorways and combat room seals to hide wall-blocked and receding distant room visuals smoothly one room per frame while keeping your current room, open doorways, straight corridors, and approaching corners instantly visible with zero pop-in. All room layouts, collisions, enemies, and loot stay completely untouched.


* **Stopped Wasted Overworld Activity & Depth Refreshes Beneath Halls**
* *Problem:* Endgame Halls float high in the sky, yet Valheim's surface spawner, world loader, water-depth camera, and biome scanner only check your horizontal map position—not your height. Even while fighting or standing inside an active Hall, the game can repeatedly scan and churn distant surface objects, surface dungeons, ore veins, and water depth miles below you.
* *Solution:* Pauses distant surface world-object creation, idle surface-object rescans, surface creature spawns, surface dungeon and zone churn, surface ore-vein shifts, and unneeded sky-altitude water-depth refreshes while inside an active sky-high Hall—keeping new Hall enemies and drops instant, world logins and expired-slot respawns fast, HUD labels and music untouched, multiplayer teammates on the surface safe, and resuming normally the instant you leave.


* **Cleaner Hall Launches, Saves & Gate Audio**
* *Problem:* Launching a Hall map right after packing it can trigger overlapping world saves that stall entry, mid-fight progress saves can hitch intense rooms, and inactive Hall gates repeatedly log harmless audio warnings in the background.
* *Solution:* Waits for any active pack save to finish before starting the launch save, holds non-critical progress saves until combat rooms settle (always saving immediately on death, logout, or exit), and silences disabled Hall gate audio spam.



### Smoother Monoliths

* **Arena Clearing & Idols**
* *Problem:* Clearing a Monolith arena and placing idols can fire bursts of cleanup and world updates on a single frame, causing noticeable freezes right as an encounter starts or finishes.
* *Solution:* Spreads Monolith arena clearing across frames and batches idol placement updates cleanly across every biome.


* **Siege-Time Protection**
* *Problem:* Moving around during a chaotic Monolith siege can trigger distant off-screen dungeon loads and unexplored zone generation mid-fight.
* *Solution:* Holds distant off-screen dungeon loads and far-away unexplored zones during active Monolith sieges while keeping your immediate area and multiplayer teammates' areas unaffected.



### Exploration & Dungeons

* **Exploration & Dungeon Pacing**
* *Problem:* Sprinting or sailing into unexplored areas can build heavy dungeons and fortresses back-to-back, while crossing near a dungeon's zone border can repeatedly tear down and reload its interior.
* *Solution:* Spaces out heavy unexplored dungeon and fortress builds, loads distant dungeon rooms smoothly across frames with breathing room after large halls, and keeps nearby dungeons stable across zone borders.


* **Smooth World Loading & Water Refresh**
* *Problem:* Streaming too many nearby objects at once, overlapping load and cleanup work on the same frame, and constantly re-rendering water depth even while standing still can make traversal feel choppy.
* *Solution:* Adapts nearby object streaming to live framerate headroom, separates loading and cleanup frames in solo play, and refreshes water depth only when you move or reshape terrain.



### Menus, Stability & Background Pacing

* **Fluid Passive Tree, Craft Tree, Hall Map Book, Equipment & Jewel UI**
* *Problem:* Opening, zooming, panning, switching tabs, or socketing large-radius Jewels in Path of Valheiman's large trees can trigger heavy multi-tile redraw stalls, while the Book of the Halls, crowded 30–40 character enemy and minion bars, cold first-enemy or summon casts, and steady-state Equipment sheet refreshes across tabs add constant per-frame overhead.
* *Solution:* Isolates dynamic overlays, animated item/minion/toolbar effects, and the tree viewport from sibling redraws, updates clicked Jewel sockets immediately while spreading surrounding tile redraws smoothly across frames, cuts open-inventory badge/tint/icon and steady-state refresh overhead while keeping tooltips, dragging, and character previews instant, skips redundant per-frame Book of the Halls, background gear/passive-sync, and covered crafting updates, trims steady-state Equipment sheet and 3D portrait sync passes across all tabs, pre-builds enemy bars during calm frames, and paces crowded enemy and minion bar refreshes smoothly under one shared frame budget.


* **Smarter Saves & Minimap**
* *Problem:* Non-critical progress saves firing mid-fight and sudden minimap pin rebuilds can freeze the screen during active gameplay.
* *Solution:* Holds non-critical progress saves until active combat settles (always saving immediately on death, logout, or exit) and reduces minimap pin rebuild stutters.


* **Valheim 1.0.30 – 1.0.32 Cleanups, Overlap Safety & Progressive Startup Status**
* *Problem:* Redundant snow checks outside Deep North, harmless log spam, stacked background timers, solo multiplayer checks, and silent mod overlaps waste frame time or cause hard-to-spot conflicts in larger modpacks.
* *Solution:* Aligns with 1.0.30+ memory cleanup, skips unnecessary Deep North snow checks in other biomes, silences harmless Deep North log spam, spreads background timers, pauses multiplayer-only checks during solo play, and streams concise grouped startup summaries in real time plus a Main Menu status line confirming active boosts (or any feature that automatically yielded to another mod).



---

## Requirements

* **Valheim** 1.0.30 – 1.0.32
* **BepInExPack Valheim** (5.4.2360 or compatible)
* **Path of Valheiman** (6.0.10 – 6.0.16, verified with **Jötunn** 2.30.3)
* Client-side only — works in both **solo** and **multiplayer** with no server install required.

---

## Configuration

Works out of the box with zero setup. Adjust any option in **Gale Mod Manager's Config Editor**, an in-game **Configuration Manager**, or `BepInEx/config/robin.valheim.pov_performance_boosts.cfg`:

1. **01. General** — Master toggle, update safety guard, and **Auto-Yield on Mod Overlap** (On by default; automatically detects mod overlaps once on Main Menu load, steps aside only conflicting features, and reports the result in a console status line).
2. **02. Combat & World Warmups** — Main-menu warmup, gear/biome/Blight pre-warming, Monolith visuals, altars, combat text, and sounds.
3. **03. Combat Efficiency** — Unused skill/weapon skipping, multi-shot reuse, rock collapse/AoE pacing, and cosmetic hit-effect limiter.
4. **04. UI, World & Background Pacing** — Exploration and dungeon pacing, Hall visual culling and surface guard, Passive/Craft Tree, HUD, and minimap smoothing, world loading, water refresh, save pacing, memory cleanup tuning, and solo stand-down.
5. **05. Diagnostics (Advanced)** — Opt-in combat and non-combat stutter loggers (**Off** by default with zero overhead).

---

## ValheimAVX Compatibility

Path of Valheiman Performance Boosts works automatically alongside ValheimAVX — no extra setup or config switches needed. When run together, ValheimAVX focuses on accelerating Valheim's core engine, while this mod keeps all of its Path of Valheiman combat, menu, Monolith, and Endgame Hall optimizations running at full strength.

### Why I Recommend ValheimAVX

Valheim uses C#, which makes the game much easier to build and mod, but adds extra overhead and forces heavy world math to run mostly one step at a time. ValheimAVX uses native C++ to rewrite Valheim's heaviest CPU jobs — terrain, world generation, grass, water waves, minimap updates, and object streaming. Because C++ speaks directly to your processor with no middleman, it can bundle large batches of calculations together and spread them across background CPU threads, getting the exact same world work done in a fraction of the time without touching the graphics or cutting anything out.

Disable your other performance mods (except mine — as it's built for Path of Valheiman) and install ValheimAVX. Get the best of both worlds!

---

## Compatibility & Troubleshooting

* **Safe with Base & Chest Mods:** Never touches chests, item drawers, smelters, or crafting-from-containers mods.
* **Reporting a Stutter:** Enable **Log Combat Stutters** or **Log Non-Combat Stutters** in **05. Diagnostics (Advanced)**, restart Valheim, reproduce the hitch, and check `BepInEx/LogOutput.log`. Turn both back **Off** afterward for zero-overhead play.
