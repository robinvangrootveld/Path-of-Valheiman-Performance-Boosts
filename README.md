<!-- POV_SLIDES_START -->
![What to Expect (Realistic Performance Gains)](https://raw.githubusercontent.com/robinvangrootveld/Path-of-Valheiman-Performance-Boosts/main/slide_01_what_to_expect.gif)

![Mod Application and its Performance Pillars](https://raw.githubusercontent.com/robinvangrootveld/Path-of-Valheiman-Performance-Boosts/main/slide_02_mod_application_and_pillars.gif)


---
<!-- POV_SLIDES_END -->




> **How This Mod Is Built**
> I manage and orchestrate the design of this mod using multiple tools, including AI tools.

# Path of Valheiman Performance Boosts

> **100% Pure Performance — Zero Gameplay Changes**
> Never alters Path of Valheiman's balance, skill trees, combat math, drop rates, recipes, or design. Works purely behind the scenes for smoother solo and multiplayer play, automatically scaling from 30fps Potato-esque laptops to 165fps Ferrari-esque desktops. Safe to add or remove at any time without affecting saves.

> **Note:**
> In a clean or light modpack, Performance Boosts + ValheimAVX is the best setup. In heavy modpacks with terrain, grass, weather, or audio overhauls, world-altering mods can occasionally clash with ValheimAVX—and since Performance Boosts auto-yields shared world features to it, you may miss out on the best of both worlds. If you run a heavy overhaul pack, try Performance Boosts standalone for a cleaner fit.

> **Feedback & Bug Reports**
> All users who report a legitimate bug within the mod, will get a mention (with their permission) next to the Fix line within the updated changelog
@futurefunktrunks on Discord - feel free to give me feedback


---



*(See the **Changelog** tab for full release notes.)*



### v4.0.0

For players running Performance Boosts on its own, v4.0.0 is the biggest leap yet. It delivers remarkably steadier standalone frame pacing compared to earlier versions. 
You will feel the difference.



### Altar of Summoning
* **Problem:** Activating a boss altar in a dense forest can trigger heavy freezes as the arena dome builds for the first time, hundreds of trees and logs clear at once, and nearby dungeons load mid-fight.
* **Solution:** Boss dome visuals and summoning effects are warmed quietly in the background so the arena opens smoothly on the very first summon. Tree clearing, burning-log cleanup, and nearby background dungeon loading are paced smoothly across frames without changing boss mechanics, arena size, or drops.

### Combat & First-Hit Smoothness

* **Main-Menu Warmup**
* *Problem:* Heavy combat, crafting, Equipment & Gem UI, Monolith, Halls, and menu systems normally set themselves up the first time you trigger them in-world, causing sharp first-hit and first-open hitches.
* *Solution:* Prepares those systems in the background on the title screen for crisper first fights and smoother first-time inventory opens.


* **Load-Time-Friendly Pre-Warming**
* *Problem:* Loading visuals, combat rules, loot tables, elite icons, and effects for Path of Valheiman's custom gear, summons, and enemies on first encounter causes sudden micro-stutters—while loading everything upfront drags out world load times.
* *Solution:* Automatically discovers Path of Valheiman's live weapons, summon staves, essences, bombs, and uniques, warming equipped and hotbar gear, current-biome enemies, combat rules, loot pools, elite rarity icons, Monolith visuals, cold elemental effects, enemy status bars, and equipment/gem icons in tiny calm-frame slices to protect load times—and caches enemy drop pools so repeated kills stay instant.


* **Skip Unused Combat Checks**
* *Problem:* During combat, Path of Valheiman repeatedly checks rules for weapon types, classes, and passives your character isn't even using, adding steady CPU overhead on every swing and hit.
* *Solution:* Pauses checks for weapon types, classes, and passives outside your active build across solo and multiplayer play, updating automatically whenever you swap gear or respec.


* **Multi-Shot, Dual-Wield, Ranged & AoE Efficiency**
* *Problem:* Multi-projectile volleys and dual-wield swings repeat identical weapon lookups during the same attack, certain ranged projectiles can trigger duplicate trail errors, and dense AoE fights or rock collapses can stack dozens of duplicate effects and updates in one frame.
* *Solution:* Reuses weapon lookups within volleys and dual-wield swings, fixes duplicate ranged projectile trail errors cleanly, batches rock collapse and AoE rock-hit updates without touching damage or ore drops, and smooths stacked cosmetic hit effects while always keeping the first instance of every distinct effect per frame.



### Blight Mist

* **Smoother Blight Entries, Storms & Status Bars**
* *Problem:* Pushing into a Blight Mist or triggering a Blight storm can build corruption visuals on the spot, while idle background scans inside Endgame Halls or clean biomes and per-frame status-bar text rebuilds add steady overhead.
* *Solution:* Prepares Blight corruption rift shaders and storm visuals in calm background steps, skips idle Blight scans inside Halls and clean overworld zones, and avoids redundant status-bar text rebuilds while keeping the Blight timer and kill progress live.



### Halls

* **Distant-Room Visual Culling & Hall Lighting**
* *Problem:* In dense multi-room Halls, the game keeps drawing distant and wall-blocked rooms, lights, and ember effects all around the dungeon even when solid stone walls or sealed combat doors hide them, while extra real-time shadow lights in Hall lobbies, boss arenas, and trial rooms strain framerates during big fights.
* *Solution:* Follows actual room doorways and combat seals to hide wall-blocked, behind-camera sealed, and receding distant room visuals smoothly one room per frame while keeping your current room, forward doorways, and approaching corners instantly visible with zero pop-in—and caps redundant real-time shadow lights while dimming distant lobby and boss-arena lights until you approach. All room layouts, collisions, enemies, and loot stay completely untouched.


* **Stopped Wasted Overworld Activity, Terrain & Depth Refreshes Beneath Halls**
* *Problem:* Endgame Halls float high in the sky, yet Valheim's surface spawner, world loader, distant landscape builder, water-depth camera, and biome scanner only check your horizontal map position—not your height. Even while fighting inside an active Hall, the game can churn distant surface terrain, outer surface zones, surface dungeons, ore veins, and water depth miles below you.
* *Solution:* Pauses distant surface landscape rebuilds (both standalone and alongside ValheimAVX), outer surface zone churn, surface world-object creation and rescans, surface creature spawns, surface dungeon loads, surface ore-vein shifts, and sky-altitude water-depth refreshes while inside an active Hall—keeping your own Hall zone, new enemies, drops, logins, respawns, HUD labels, music, and surface multiplayer teammates 100% responsive, and resuming immediately when you leave.


* **Cleaner Hall Launches, Saves & Gate Audio**
* *Problem:* Launching a Hall map right after packing it can trigger overlapping world saves that stall entry, mid-fight progress saves can hitch intense rooms, and inactive Hall gates repeatedly log harmless audio warnings in the background.
* *Solution:* Waits for any active pack save to finish before starting the launch save, holds non-critical progress saves until combat settles, and silences disabled Hall gate audio spam.



### Monoliths

* **Instant Wave Kills, Faster Dome Activation & Smooth Boss Summons**
* *Problem:* Killing Monolith guardians can trigger expensive full-scene scans on every kill (causing heavy multi-kill AoE freezes), activating a Monolith or boss-altar dome can stall on cold visuals and arena clearing, and idol placement can fire bursts of updates on a single frame.
* *Solution:* Tracks active Monolith stones directly for instant guardian-kill checks, pre-warms and reuses Monolith and boss-altar dome visuals and shapes, and paces idol placement and large arena tree and fire clearing smoothly across every biome.


* **Siege-Time Protection**
* *Problem:* Moving around during a chaotic Monolith siege can trigger distant off-screen dungeon loads and unexplored zone generation mid-fight.
* *Solution:* Holds distant off-screen dungeon loads and far-away unexplored zones during active Monolith sieges while keeping your immediate area and multiplayer teammates' areas unaffected.



### Exploration & Dungeons

* **Exploration, Async Location & Dungeon Pacing**
* *Problem:* Sprinting or sailing into unexplored areas can freeze the screen while assembling massive Deep North villages, Ashlands fortresses, Mistlands structures, and oversized dungeon rooms in a single frame, trigger background loading bursts, or repeatedly unload and reload a dungeon interior near a zone border.
* *Solution:* Streams large world locations and oversized dungeon rooms asynchronously across multiple frames using split-piece assembly, flushing cleanly before world saves and running smoothly alongside HD texture overhaul mods. Budgets background asset preloading during active solo play while eliminating missing-location retry/log storms and world-unload errors. Coordinates heavy unexplored dungeon builds under a shared frame budget and keeps nearby dungeons stable across zone borders.


* **Smooth Terrain, Distant Landscape, Grass & Steady-State World Speedups (Standalone Mode)**
* *Problem:* Crossing biome borders, reshaping terrain, sailing past water surfaces, wandering Mistlands fog, or running periodic zone cleanup scans can trigger multi-tile terrain and grass rebuild storms alongside steady per-frame CPU overhead.
* *Solution:* Spreads near-terrain rebuilds, distant landscape refreshes, and forced grass regrowth nearest-first across frames (always keeping your footing, world-load terrain, and teleports immediate); speeds up grass placement with direct terrain sampling; caches active water surface materials; uses an instant per-zone lookup for zone expiry checks; streamlines Mistlands mist particle filtering while keeping all Path of Valheiman wisp bonuses intact; and automatically yields each overlapping module cleanly to ValheimAVX or another terrain/grass mod when **Auto-Yield on Mod Overlap** is On.


* **Smooth World Loading & Water Refresh**
* *Problem:* Streaming or cleaning up too many nearby objects in one frame, overlapping load and cleanup work, and constantly re-rendering water depth while standing still can make traversal feel choppy.
* *Solution:* Shares a live framerate budget across standalone nearby object loading and out-of-range cleanup, separates loading and cleanup frames in solo play, and refreshes water depth only when you move or reshape terrain.



### Menus, Stability & Background Pacing

* **Instant Item Tooltips & Character Sheet**
* *Problem:* The very first item hover of a session loads tooltip card art, fonts, and icons synchronously, while closing or switching hovers destroys and rebuilds dozens of UI elements—and opening or refreshing the Character Sheet can hitch while rebuilding off-screen stat rows.
* *Solution:* Prepares tooltip card art, fonts, symbols, and reusable UI pools across calm post-spawn frames, keeps recycled tooltip elements alive between hovers while caching unchanged tooltips, and upgrades the Character Sheet with row reuse and visible-first updates.


* **Fluid Skill Tree, Crafting Tree, Equipment Portrait & HUD UI**
* *Problem:* Opening, closing, switching tabs, panning, zooming, hovering nodes, or socketing jewels in Path of Valheiman's large trees can trigger heavy UI redraw stalls; first-time and warm inventory opens can hitch on cold 3D portrait setup and UI scans; and crowded enemy/minion bars, the Buff Strip, and the Book of the Halls add steady per-frame overhead.
* *Solution:* Pre-loads both trees quietly across calm frames and keeps tabs, panning, zooming, search typing, node tooltips, Mastery hovers, weapon damage previews, jewel socketing, and batched point commits smooth and responsive with far less idle overhead. Finishes hidden 3D character portrait preparation across calm startup frames—preserving full live portrait animation smoothness when the Equipment screen is open—and trims warm inventory reopen and Equipment sheet refresh overhead. Adapts Buff Strip timing to buff durations and persistent gem gauges, skips redundant Book of the Halls and covered crafting updates, and coordinates enemy and minion bar refreshes smoothly under one shared budget.


* **Smooth Background World Auto-Saves, Idle Saves & Minimap Protection**
* *Problem:* Periodic world auto-saves on large worlds can freeze gameplay for around a second while preparing world data, non-critical progress saves firing mid-fight can cause sudden hitches, and overworld minimap pin rebuilds add recurring stutters.
* *Solution:* Prepares periodic world auto-saves gradually across calm frames while writing standard Valheim save files (always saving immediately on logout or exit and stepping aside automatically if an external save mod is installed), holds non-critical progress saves until you genuinely pause, use a portal, or sleep, and reduces overworld minimap pin scan and rebuild stutters without altering Hall minimaps.


* **Cleanups, Overlap Safety & Accurate Console Status**
* *Problem:* Redundant snow checks outside Deep North, harmless log spam, stacked background timers, solo multiplayer checks, and silent mod overlaps waste frame time or clutter startup logs in larger modpacks.
* *Solution:* Aligns with modern memory cleanup, skips unnecessary Deep North snow checks in other biomes, and stops harmless equipment, particle velocity, and repeated missing-location log spam. Spreads background timers, pauses multiplayer-only checks in solo play, and detects grass & terrain overhaul mods cleanly while keeping direct grass ground sampling active when external GPU grass is turned off. Logs clean single-line startup progress with self-calibrating time estimates, plus a Main Menu status banner showing your live loaded module count and each individual yielded module.



---

## Known Upstream / Engine Limits

* **First-Time Skill & Crafting Tree Pre-Loading:** Path of Valheiman's 4,343-node Skill Tree and 1,047-node Crafting Tree pre-load quietly across calm post-spawn frames; opening either tree immediately after spawning finishes any remaining setup on demand before switching to fast cached opens and tab switches.
* **Dense Ashlands Endgame Hall Rooms:** Single active Ashlands rooms with 30-enemy waves can still reach 1,800–4,600 draw calls due to room geometry density even with all non-adjacent cells culled.
* **Teleport First-Time Zone Generation:** Teleporting into unexplored zones containing ungenerated dungeons (such as Burial Chambers) triggers vanilla Valheim's synchronous location placement pass on arrival.

---

## Requirements

* **Valheim** 1.0.30 – 1.0.32 (Unity 6 / 6000.0.85f2)
* **BepInExPack Valheim** (5.4.2360 or compatible)
* **Path of Valheiman** (7.5.0 – 7.6.3)
* **ValheimAVX** (optional — full automatic coexistence with 1.1.33+; yields overlapping world, terrain, grass, water, mist, and streaming modules automatically when **Auto-Yield on Mod Overlap** is enabled while keeping all Path of Valheiman combat, UI, Monolith, and Endgame Hall optimizations active)
* Client-side only — works in both **solo** and **multiplayer** with no server install required. Zero changes to Path of Valheiman balance, combat math, drops, or visuals.

---

## Configuration

Works out of the box with zero setup. Adjust any option in **Gale Mod Manager's Config Editor**, an in-game **Configuration Manager**, or `BepInEx/config/robin.valheim.pov_performance_boosts.cfg`:

1. **01. General** — Master toggle, update safety guard, and **Auto-Yield on Mod Overlap** (On by default; automatically detects mod overlaps on startup and Main Menu load, steps aside only overlapping features, and reports a compact status line).
2. **02. Combat & World Warmups** — Main-menu warmup, gear/biome/Blight pre-warming, Monolith visuals, altars, combat text, and sounds.
3. **03. Combat Efficiency** — Unused skill/weapon skipping, multi-shot reuse, rock collapse/AoE pacing, and cosmetic hit-effect limiter.
4. **04. UI, World & Background Pacing** — Async location and dungeon streaming, exploration and fast zone-expiry pacing, **Smooth Terrain & Distant Landscape Rebuilds**, **Smooth Grass & Clutter Regrowth** (with direct terrain height & vegetation-mask sampling), **Water Material Cache**, **Mistlands Mist Filtering**, Hall visual culling and surface guard, Passive/Craft Tree, HUD, and minimap smoothing, world loading, water refresh, **Smooth Background World Auto-Saves**, out-of-combat save pacing, memory cleanup tuning, and solo stand-down.
5. **05. Diagnostics (Advanced)** — Opt-in combat and non-combat stutter loggers (**Off** by default with zero overhead).

---

## ValheimAVX Compatibility

Path of Valheiman Performance Boosts works automatically alongside ValheimAVX — no extra setup or config switches needed. When run together with **Auto-Yield on Mod Overlap** enabled, overlapping world streaming, async location and dungeon streaming, terrain, distant landscape, grass, water material caching, zone expiry, and Mistlands mist modules step aside cleanly at startup for ValheimAVX, while all Path of Valheiman combat, menu, tooltip, Blight Mist, Monolith, and Endgame Hall optimizations (including sky-Hall distant surface terrain protection) keep running at full strength.

### Why I Recommend ValheimAVX

Valheim uses C#, which makes the game much easier to build and mod, but adds extra overhead and forces heavy world math to run mostly one step at a time. ValheimAVX uses native C++ to rewrite Valheim's heaviest CPU jobs — terrain, world generation, grass, water waves, minimap updates, and object streaming. Because C++ speaks directly to your processor with no middleman, it can bundle large batches of calculations together and spread them across background CPU threads, getting the exact same world work done in a fraction of the time without touching the graphics or cutting anything out.

Disable your other performance mods (except mine — as it's built for Path of Valheiman) and install ValheimAVX. Get the best of both worlds!

---

## Compatibility & Troubleshooting

* **Safe with Base & Chest Mods:** Never touches chests, item drawers, smelters, or crafting-from-containers mods.
* **Automatic Modpack Coexistence:** Automatically detects overlapping UI, texture, terrain, grass, audio, and save mods on startup—stepping aside only where needed and listing active and yielded modules on the Main Menu.
* **Reporting a Stutter:** Enable **Log Combat Stutters** or **Log Non-Combat Stutters** in **05. Diagnostics (Advanced)**, restart Valheim, reproduce the hitch, and check `BepInEx/LogOutput.log`. Turn both back **Off** afterward for zero-overhead play.

*Source visible for transparency. Please don't redistribute publicly — this will prevent players from running into fragmented versions and mod conflicts.*
