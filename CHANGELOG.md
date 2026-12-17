# Changelog

## [4.0.2]

### Additions & Improvements
- **Smooth Background World Auto-Saves:** Periodic world auto-saves now prepare gradually across calm frames instead of freezing gameplay on large worlds, using standard Valheim save files. Logout and exit saves remain immediate, and this feature steps aside automatically if an external save mod is installed.
- **Smooth Dungeon Streaming with HD Texture Overhauls:** Background dungeon room streaming now runs alongside HD texture overhaul mods, handing off each finished room cleanly so dungeons stay smooth and fully textured.
- **Crisper Spawn & Biome Entry Warmups:** Heavy combat aura and biome enemy texture warmups now spread across smaller calm-frame steps for smoother world spawns and biome crossings.
- **Smarter Grass & Terrain Mod Coexistence:** Direct grass ground sampling stays active alongside grass & terrain overhaul mods whenever their GPU grass option is turned off, and steps aside automatically if you switch it on in-game.
- **Cleaner Startup Console & Loaded Module Count:** Startup loading now prints tidy single-line progress with self-calibrating time estimates and your live game and Path of Valheiman versions, while the main-menu banner shows your active loaded module count.

---

## [4.0.1]

### Fixes & Coexistence
- **Movement Skill Gems (Updraft & more):** Fixed non-Raven's Shadow players getting stuck in the jump animation when casting Updraft, Lightning Step, Bone Swap, Earth Dive, or Grapnel Bolt, and hardened Gem Board detection on load and gem swaps.
- **Combat Pre-Warming with UI Mods:** UI & equipment overhaul mods now only pause Equipment Sheet and tooltip warmups, keeping combat, shader, loot-beam, and audio pre-warming active to eliminate first-hit stutters.
- **External Save Mod Compatibility:** Re-enabled background location and dungeon streaming alongside external save mods while keeping save pacing yielded cleanly (and stepping aside dungeon room streaming for dungeon texture overhauls).
- **Cleaner Startup Notice:** Removed duplicate mod entries from the main-menu coexistence banner so each yielded category appears once cleanly.

---

## [4.0.0]

### Highlights
- **Full Standalone World & Terrain Engine:** Brings paced terrain rebuilds, direct grass sampling, async location and dungeon streaming, water material caching, and Mistlands mist filtering—cutting stutters over 33.3 ms by **89.7%** and lifting 1% low FPS by **+190.0%** over baseline with no external engine mod required.
- **Native ValheimAVX 1.1.33 Coexistence:** Automatically yields 14 overlapping world, terrain, and streaming features when ValheimAVX is present while keeping all Path of Valheiman combat, UI, Monolith, and Endgame Halls optimizations active (**-57.1%** lower coexistence update overhead than v3.1.1).
- **Valheim 1.0.30–1.0.32 & Path of Valheiman 7.5.0–7.5.7 Support:** Full compatibility with Unity 6 (6000.0.85f2), Deep North snow-check short-circuiting, Path of Valheiman 7.5.7 combat/loot/Blight Mist guards, and native handoffs to Path of Valheiman's built-in arena clearing and Hall surface biome checks.

### Added
- **Standalone World & Terrain (auto-yielded under ValheimAVX):** Deferred terrain pacing with off-thread collision baking and render reuse, non-blocking async/split location and dungeon streaming, boundary dungeon reload protection, direct grass ground sampling with paced regrowth, water material caching, instant zone instance indexing, Mistlands mist filtering, non-snow biome short-circuits, and rock-collapse coalescing.
- **Combat, UI & Endgame Halls:** Expanded build-scoped combat gating to 374 verified checks, Path of Valheiman 7.5.7 ranged-trail/loot/Monolith/Blight Mist guards, Endgame Halls distant-room culling, lighting/audio/sky-Hall surface guards, tooltip and Character Sheet pooling/caching, and log-spam plus mid-session memory-cleanup guards.

### Improved
- **9-Biome Camera Tour vs. Baseline:**
  - **Standalone:** Avg FPS 112.28 -> 120.56 (**+7.4%**), 1% Low 15.02 -> 43.55 (**+190.0%**), P99.9 114.99 -> 30.76 ms (**-73.3%**), stutters over 33.3 ms 262 -> 27 (**-89.7%**).
  - **With ValheimAVX 1.1.33:** Avg FPS 112.28 -> 122.99 (**+9.5%**), 1% Low 15.02 -> 42.46 (**+182.7%**), P99.9 114.99 -> 26.33 ms (**-77.1%**), stutters over 33.3 ms 262 -> 20 (**-92.4%**).
- **Final Release Polish:**
  - Eliminated duplicate same-frame item tooltip redraws, coalesced redundant layout rebuilds, cached weapon tooltip DPS lookups, and warmed rich item tooltips ahead of first hover.
  - Replaced full-asset image scanning during Equipment Sheet spawn prewarm and time-sliced sheet, hotbar, Gem Board, and Character Sheet setup across calm frames.
  - Switched Endgame Halls particle suppression to emitter/renderer visibility (stopping room-clear velocity-curve warning bursts) and cached per-room light/particle lists to remove recurring 0.5 s frame spikes in cleared Ashlands Halls.
  - Grouped the startup coexistence log banner by feature category for cleaner BepInEx output.

---

## [3.2.1]

### Updates
- **Eliminated Large Landmark Stutters in Deep North, Ashlands, Mistlands & Swamp (Standalone Mode):** Upgraded split-piece location streaming with reload-stable cross-piece reference remapping (including level-of-detail groups and physics joints), multi-level container flattening for wrapped landmarks, strict inactive background staging with a single in-flight background batch at a time, priority-ordered budgeted activation (gameplay-critical structures and closest pieces first), and a lightweight anti-stacking guard that avoids piling location work onto heavy engine load frames without starving pending spawns.
- **Accurate Startup Log Status:** Updated the `[2/8]` startup progress line to accurately reflect when ValheimAVX is installed with its streaming and terrain options turned off.

---

## [3.2.0]

### Additions
- **Non-Blocking Async & Split-Piece Location and Dungeon Streaming (Standalone Mode):** Streams large Deep North, Ashlands, Mistlands, and Mountain landmarks plus oversized dungeon rooms asynchronously across multiple frames using time-sliced analysis, recursive split-piece assembly (subdividing large child containers into bounded pieces), and budgeted activation (with bounded concurrency, clean save-time flushing, and safe cancellation on unload), closing both the synchronous startup backdoor and mid-load freezes. Automatically yields to ValheimAVX when installed.
- **Four Pure-C# Steady-State CPU Speedups (Standalone Mode):** Added caller-level water surface material caching, direct terrain height and vegetation-mask grass sampling (folded into **Smooth Grass & Clutter Regrowth**, with automatic accuracy self-check), an instant per-zone lookup index for periodic zone expiry checks (folded into **Pace Unexplored Zone & Dungeon Generation**, with automatic accuracy self-check), and snapshot-based Mistlands mist particle filtering (preserving Path of Valheiman wisp hooks). Every module yields cleanly to its ValheimAVX counterpart when **Auto-Yield on Mod Overlap** is On.

### Updates
- **Tighter Calm-Frame Pre-Warming & Early Loot/Tooltip Prep:** Row-sliced procedural Raven furrow texture generation and capped all multi-step combat warmup slices to prevent single-frame prewarm spikes, while moving time-sliced loot gear-pool construction and tooltip warmup earlier in the post-spawn pass so first combat kills and first item hovers stay instant.
- **Accurate Startup Banner Labels:** Split individual module labels on the Main Menu status banner (including separating Grass Pacing and Grass Ground Sampling from Terrain Pacing) so yielded features are always reported accurately instead of grouped under broad shared labels.

### Fixes
- **Eliminated Location Retry/Log Storm & World-Unload Error:** Added a session-scoped missing-location cache, per-proxy retry cadence, repeated missing-location warning suppression after the first occurrence per location, and a defensive zone-loading teardown guard to eliminate tens of thousands of wasted retries/warnings and prevent world-unload dictionary errors.
- **Eliminated Pre-Menu Grass Mod Warnings:** Moved grass-mod overlap checks earlier in startup before Main Menu initialization so grass pacing and direct grass sampling yield cleanly before grass & terrain overhaul mods can log pre-menu warnings.

---

## [3.1.1]

### Updates
- **Smarter Mod Coexistence & Precision Yielding:** Refined startup overlap checks so non-intrusive tracking hooks from other mods no longer cause World Streaming, Dungeon Pacing, Combat hit-effect limiting, or Shielded Enemy Cleanup Guard to step aside unnecessarily, while still preserving full audio ownership for audio overhaul mods.
- **ValheimAVX Cleanup Fallback & Grass / Water Coexistence:** When ValheimAVX is installed alongside an audio overhaul mod that causes ValheimAVX to skip its own scene-cleanup pacing, our standalone cleanup pacer and zone-border dungeon stability now activate cleanly without touching ValheimAVX's world object loading. Grass regrowth pacing also now steps aside cleanly when grass & terrain overhaul mods manage grass updates, and Smart Water & Shoreline Refresh now co-runs smoothly alongside HD texture overhaul mods.
- **Evergreen Settings Descriptions:** Removed specific game version numbers from in-game configuration menu descriptions so every setting stays clear and timeless across future Valheim and Path of Valheiman updates, without changing any setting names, defaults, or saved configurations.

---

## [3.1.0]

### Updates
- **Dramatically Faster Game Startup:** Eliminated repeated full-assembly type scans during mod startup, cutting load time from well over a minute down to just a few seconds while keeping every in-game boost, visual guardrail, and ValheimAVX coexistence rule running at full strength.
- **Live Startup Progress Readout:** Added a clear 8-step loading sequence to the BepInEx console with rough load estimates and actual total load time—automatically noting modules handed off to ValheimAVX so you always know the game is actively loading.

### Fixes
- **Equipment Panel "Cells Only" Portrait Fix:** Stopped the 3D character portrait from showing behind the compact slot grid when Path of Valheiman's Equipment panel is set to "Cells only, without the character" (both on world load and when toggling the panel live), and skipped unnecessary portrait setup while compact mode is saved.

---

## [3.0.0]

### Additions
- **Native ValheimAVX Coexistence:** Automatically yields overlapping streaming, terrain, and grass modules to ValheimAVX while keeping every Path of Valheiman boost running at full strength.
- **Standalone Terrain, Landscape & Grass Pacing:** Spreads near-terrain rebuilds, distant landscape refreshes, and grass regrowth smoothly across frames while keeping footing and teleports instant.
- **Monolith Wave & Save-Freeze Protection:** Replaced heavy guardian-kill scene scans with instant tracking, sped up dome activation, and held post-siege saves until you pause, teleport, or autosave.
- **Full Tooltip & Hidden Portrait Prewarm:** Time-slices tooltip art, fonts, icons, pre-bound reusable text/image pools, deterministic offscreen first-draw warmup, and hidden 3D portrait setup across calm startup frames for near-instant first opens and hovers.
- **First-Hit Combat Prep & Ranged Trail Fix:** Warms combat rules and loot pools in the background, time-slices elite icon loading, and stops duplicate trail errors on ranged projectiles.

### Updates
- **Path of Valheiman 7.5.7 Support:** Verified and updated across all systems for Valheim 1.0.30–1.0.32 and Path of Valheiman 7.5.0–7.5.7.
- **Passive Tree, Masteries, Jewels & Character Sheet:** Smoother node/Mastery clicks, jewel settling, and sheet refreshes with full live portrait smoothness and immediate jewel radius rings.
- **Endgame Halls Surface Guard & Culling:** Blocks wasted sky-Hall distant landscape and outer surface churn in both standalone and ValheimAVX play, with tighter lighting and sealed-room culling.
- **Lighter HUD, Blight Mist & World Pacing:** Skips idle Blight Mist scans, adapts Buff Strip refresh pacing, and coordinates standalone streaming and cleanup under one shared frame budget.
- **Cleaner BepInEx Startup Console:** Replaced verbose startup dumps with one concise load line and a short grouped pre-menu status banner.

### Retired Boosts (PoV v7.0+ Adopted)
- **Monolith Arena Clearing & Idol Physics Sync:** Handed obstacle clearing and idol physics updates over to Path of Valheiman's native paced systems while keeping fire, burned-log, and dome smoothing active.
- **Duplicate Enemy Status-Bar Pool:** Retired our custom enemy bar pool in favor of Path of Valheiman's built-in status-bar pool while still pre-filling it during calm frames.
- **Endgame Hall Surface Biome Override:** Yields sky-Hall biome checks cleanly to Path of Valheiman's native Hall biome guard.
- **Legacy Equipment Defences, Buff Strip & Combat Micro-Guards:** Retired redundant 6.x workarounds for equipment defense caching, legacy buff-bar rebuilds, leech checks, and wave-effect gating now handled natively by Path of Valheiman.

---

## [2.3.7]

**Combat**
- Reduced background gear, quiver, ring, and passive-effect overhead across all builds.
- Pre-built and recycled enemy status bars across waves to cut multi-enemy setup spikes.
- Reduced projectile and dual-wield spikes, with a room-wide cap on stacked duplicate cosmetic hit effects.

**UI & HUD**
- Improved passive tree opening speed and smoothed settled jewel and portal aura updates for higher frame rates with full jewel radius visuals intact.
- Moved animated hotbar, minion, and gear-toolbar overlays onto dedicated layers to cut full-HUD redraw stalls.
- Cut redundant equipment-sheet and open-inventory overhead and removed the delayed reopen hitch while keeping tooltips, dragging, and character preview instant.

**Endgame Halls**
- Improved distant room hiding during combat.

**Monoliths**
- Improved heavier arena clearing.

**Warmups**
- Expanded main-menu and calm-frame preparation to trim spawn-in hiccups and cover cold lightning, storm, infusion, and sceptre effects and sounds before their first trigger.

### Minor Changes

**Endgame Halls**
- Cached dungeon room lists for the Hall minimap and tracked active Hall hazard props directly instead of rescanning the scene.

**Streaming**
- Skipped redundant surface object sorting while inside Endgame Halls.

**UI & HUD**
- Cached tooltip truncation scans and skipped idle minion HUD updates when summons are unchanged.

**Stability**
- Improved water-refresh compatibility with external performance tools.
- Added cleaner progressive BepInEx startup summaries.

---

## v2.3.5

* **Clearer Mod-Overlap Startup Notices:** The startup BepInEx console notification now lists any performance feature that stepped aside and names the mod it stepped aside for, giving you a clear choice to keep that mod active or disable it to use our feature instead. This will improve compatibility in larger modpacks.

---

## v2.3.4

* **Valheim 1.0.32 Support:** Verified and updated compatibility for Valheim 1.0.32 with zero gameplay changes.
* **Hardened Water & Shoreline Refresh:** Added safety checks to step aside cleanly if another visual or FPS mod alters depth refreshes—eliminating log spam and preventing FPS drops.

---

## v2.3.3

* **Smooth Equipment Portrait Doll:** Fixed a regression that caused the 3D character portrait in the Equipment screen to feel choppy after opening menus or pre-warming, keeping idle sway, hover zoom, and drag rotation smooth while still protecting fullscreen tree transitions.
* **Faster Craft-to-Passive Tree Tab Switches:** Ensured Ascendancy points and nodes load immediately when switching from the Crafting Tree back to the Passive Tree without repeated tabbing, and trimmed redraw freezes during tab switches and tree zoom changes.
* **Smoother Blight Mist, Enemy Bars, HUD & Rock Collapses:** Pre-warmed Blight corruption visuals in calm steps, kept recycled enemy status/ailment bars on the main HUD without extra layout rebuilds, reduced idle HUD memory churn, and smoothed multi-hit rock collapses and AoE bursts without affecting damage or drops.

---

## v2.2.0

* **Automatic ValheimAVX Support:** Works out of the box with ValheimAVX 1.1.31 and newer with zero setup. Both mods now share the workload automatically so you get full speed with no conflicts.
* **Stronger Endgame Hall & Monolith Protection:** Kept Path of Valheiman's Endgame Hall and Monolith safeguards active even when ValheimAVX is installed, preventing unnecessary background spawns and stutter during heavy runs.
* **Config Layout:** Updated. Your existing settings migrate automatically on first launch.

---

## v2.1.1 — Endgame Hall Dungeon Fix, Multiplayer Hardening & Granular Auto-Yield

Pure-performance update closing a major Endgame Hall dungeon-loading gap, hardening multiplayer Hall runs across listen servers and split-world groups, and making Hall Auto-Yield granular—with zero gameplay changes and zero new config toggles.

* **Fixed Vanilla Sky-Interior Dungeons Loading Beneath Halls:** Swamp Sunken Crypts, Burial Chambers, Troll Caves, Frost Caves, and Infested Mines float high in the sky alongside Endgame Halls, which previously slipped past the surface-height check. Endgame Hall protection now defers any off-altitude dungeon while you are inside a Hall and resumes it smoothly when you leave.
* **Multiplayer Host & Wide-Party Hardening:** Fixed an edge case where a host inside an Endgame Hall could defer unexplored overworld locations for teammates exploring elsewhere on the map, and hardened Hall detection so protection stays engaged when groups spread across large Hall Maps or run lower simulation distances.
* **Granular Hall Auto-Yield:** Split Endgame Hall protection into independent dungeon, spawn, and biome guards under the existing Hall guard toggle—so an overlap with creature or spawn-control mods only yields surface spawn suppression while keeping dungeon deferral and the Hall biome guard active.
* **Multiplayer Tip:** When running an Endgame Hall together in co-op, all players entering the Hall should have this mod installed so no unmodded teammate who owns a nearby zone triggers surface creature spawns beneath the Hall.

---

## v2.1.0 — Valheim 1.0.31 Support, Automatic Mod-Overlap Safety & Hall/Inventory Smoothness

Pure-performance release bringing automatic feature-level mod-overlap protection, a clear Main Menu status line, a universal Endgame Hall biome guard, and smoother first-time Equipment & Gem UI opening—with zero gameplay changes and zero runtime overhead during play.

### Automatic Mod-Overlap Safety & Clear Main Menu Status

* **Automatic Mod-Overlap Safety (`Auto-Yield on Mod Overlap`):** Enabled by default in **01. General** right beside **Allow Untested Versions**. Runs a single lightweight check once on the Main Menu after all mods finish loading (zero overhead during gameplay). If another installed mod behaviorally overlaps with a specific boost, only that overlapping feature steps aside cleanly while everything else keeps running—pausing the entire mod only if a core lifecycle system conflicts.
* **Clear Main Menu Status Line:** Prints one status line near the bottom of the BepInEx console (mirrored once to `BepInEx/LogOutput.log`) on Main Menu load so you can confirm at a glance that everything is active—or see exactly which feature stepped aside and why.

### Universal Endgame Hall Biome Guard

* **Eliminated Overworld Biome Noise Inside Halls:** Stops Valheim from running once-per-second surface biome checks while you are inside elevated Endgame Halls—eliminating repeated biome warning log spam, false overworld biome banners (such as "Ocean"), background music flickering, and unnecessary surface biome pre-warming across all biome boundaries. Resumes normal overworld biome detection immediately upon leaving the Hall.

### Smoother First-Time Inventory & Equipment Opening

* **Faster First Inventory Open:** Moves Path of Valheiman's Equipment and Gem UI code warmup onto the background Main Menu startup thread and gently pre-warms static slot icons and gem graphics one step per quiet frame after spawn—automatically standing down whenever an external equipment UI mod is hosting equipment slots.

---

## v2.0.0 — Valheim 1.0.30 & Path of Valheiman 6.0.16

Large pure-performance update bringing smoother exploration, faster Passive Tree & Jewel browsing, steadier Monoliths and Endgame Halls, and full Valheim 1.0.30 / Path of Valheiman 6.0.16 support—with zero changes to gameplay, balance, or loot.

### Built for Valheim 1.0.30 & Upgraded Diagnostics

* **Valheim 1.0.30 & Path of Valheiman 6.0.16 Ready:** Verified across live game and mod updates, aligned cleanly with 1.0.30's background memory cleanup, and skips unnecessary Deep North snow checks in other biomes.
* **Vanilla Stability Cleanups:** Silences universal Deep North missing-texture log spam with no visual change and hardens Plains shield-effect cleanup.
* **Upgraded Opt-In Diagnostics:** Expanded Valheim 1.0.30 release-build stutter logging with clearer frame breakdowns and exit summaries—Off by default with zero overhead.

### Smoother Passive Tree & Jewel UI

* **Fluid Tree & Jewel Browsing:** Separates animated overlays and Jewel layers from the main tree so hovering, zooming, and socketing Jewels no longer redraw the entire tree.
* **Faster Repeat Opens:** Significantly reduces idle open-tree hitches, speeds up repeat opens, and prevents mid-session menu cleanup pauses—with zero cost while closed.

### Smoother Monoliths & Sieges (All Biomes)

* **Lighter Activation & Early Waves:** Prepares Monolith dome visuals and your current biome's runic guardians gradually during calm moments before combat starts.
* **Smoother Arena Clearing & Idols:** Spreads Monolith arena obstacle clearing across frames and batches idol placement updates cleanly with identical physics and layout.
* **Siege-Time World Protection:** Holds distant off-screen dungeon loads and far-away unexplored zones until your active Monolith siege finishes, while keeping your immediate area and multiplayer teammates' areas loading normally.

### Smoother Endgame Halls

* **Distant-Room Visual Culling**
* *Problem:* In large multi-room Halls, the game keeps drawing distant rooms far down the dungeon even when they are completely blocked by stone walls. As you push deeper into a run, rendering dozens of unseen rooms at once can cause heavy, sustained framerate drops during big fights.
* *Solution:* Temporarily hides visuals on far-away rooms (well beyond your current room and connecting corridors, so nothing pops in) and restores them smoothly as you approach. All room layouts, collisions, enemies, and loot stay completely untouched while delivering noticeably steadier framerates across long runs.


* **Stopped Wasted Overworld Activity Beneath Halls**
* *Problem:* Endgame Halls float high in the sky, yet Valheim's surface spawner and world loader only check your horizontal map position—not your height. While you fight inside a Hall, the game keeps spawning overworld creatures, loading surface dungeons, and building terrain far below you in areas you cannot even reach.
* *Solution:* Pauses surface creature spawns, surface dungeon reloads, and overworld churn directly beneath sky-high Halls while you are inside—staying multiplayer-safe so teammates on the surface continue playing with normal spawns and world loading.


* **Cleaner Hall Launches, Saves & Gate Audio**
* *Problem:* Launching a Hall map right after packing it can trigger overlapping world saves that stall entry, mid-fight progress saves can hitch intense rooms, and inactive Hall gates repeatedly log harmless audio warnings in the background.
* *Solution:* Waits for any active pack save to finish before starting the launch save, holds non-critical progress saves until combat rooms settle (always saving immediately on death, logout, or exit), and silences disabled Hall gate audio spam.



### Exploration Pacing

* **Steadier World Exploration:** Spaces out heavy unexplored dungeon, village, and fortress loading while keeping the ground around you responsive.
* **Smoother Background Dungeons:** Loads distant dungeon rooms gradually across frames, adding brief breathing room after large Deep North halls to reduce back-to-back hitches while still finishing immediately when you approach.
* **Zone-Border Stability:** Keeps nearby loaded crypts, caves, and fortresses steady when fighting across zone borders instead of repeatedly unloading and reloading them.

### Universal Combat Pre-Warming (Load-Time Friendly)

* **Automatic Gear & Summon Support:** Automatically discovers Path of Valheiman's live weapons, summoning staves, essences, bombs, and unique gear—warming equipped items and hotbar gear quietly with no hardcoded lists.
* **Built to Protect Load Times:** Breaks preparation into small calm-frame steps scoped only to your active gear and current biome to affect load times as little as possible in exchange for smoother gameplay.

### ValheimAVX Status Notice

* **Temporarily Stepping Away from ValheimAVX Co-op Features: Active ValheimAVX cooperation toggles are temporarily paused in v2.0.0 (the config category remains visible, with a status note).**

---

## v1.0.0

* Initial standalone public release for Valheim 1.0.21 and Path of Valheiman 6.0.10 – 6.0.15.
* Added background main-menu code warmup and quiet-frame pre-warming for equipped gear, current-biome enemies, loot drops, lighting, weather shifts, altars, and short sound effects.
* Added build-aware combat skipping for unused skills and weapons, multi-shot stat reuse, and a cosmetic-only overlapping hit-effect limiter.
* Added faster Passive & Craft Tree toggling, minimap spike protection, out-of-combat save pacing, timer spreading, and solo network stand-down.
* Added FPS-adaptive world object loading, solo alternating load/cleanup frames, smart water/shoreline refresh, optional ValheimAVX cooperation toggles (Off by default), and opt-in stutter loggers.
