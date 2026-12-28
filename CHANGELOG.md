# Changelog


## v5.0.0

### Renamed & Restructured
Pure Immersion
Complete architectural and engineering overhaul from top to bottom.

## 4.3.5

### Neutral
- **Fixed:** overlapping stat rows and a misplaced golden divider block in the top-left corner of the Character Stats panel (most noticeable on the Other tab). **-Thanks to the user Knorke for pointing out this bug**

## 4.3.4

### Higher Impact
- **Update:** Skill Tree and Crafting Tree updates — opening, closing, and switching tabs now feel crisper and more responsive.
- **Update:** smoother panning and zooming across both trees, even when fully zoomed out.
- **Update:** quieter, frame-paced tree pre-loading reduces post-spawn stalls and makes your first tree open faster.
- **Update:** snappier node tooltips, Mastery hovers, weapon damage previews, jewel socketing, and batched point commits with less memory churn.

### Lower Impact
- **Update:** smoother Skill Tree search typing and lower idle overhead while a tree is open—even over your inventory.
- **Fixed:** redundant per-frame combat gear and gem rescans.

### Neutral
- **Addition:** compatibility for Valheim 1.0.32 and Path of Valheiman 7.6.3, including Item Sockets, Quick Cast, Boss Gems, and Crafting Tree updates.
- **Fixed:** wiki popups appearing behind tooltips, damage previews, and inventory bags.

## 4.1.0

### Higher Impact
- **Addition:** a shared per-frame time ceiling now coordinates world streaming, dungeon work, and teardown so background tasks cannot stack into a single-frame hitch.
- **Addition:** recent location and dungeon assets stay cached in memory and load one at a time in the background while holding off cache cleanups on busy frames, smoothing out travel stalls.
- **Addition:** grass and clutter pooling recycles patches reliably across all biomes including the Ashlands and Deep North—skipping empty ocean rescans—and terrain rebuilds now reuse pooled buffers to cut memory churn and GC pauses.
- **Addition:** large removed structures and expired zones tear down gradually across frames—including departing zones when portaling—while still clearing arrival areas cleanly.
- **Update:** mid-sized ruins and settlements—including ones with torches or ambient sounds—now spread across multiple frames instead of spawning all at once.
- **Fixed:** ground snapping and approaching surface dungeons no longer trigger full-world terrain rebuilds or sudden single-frame stalls.

### Lower Impact
- **Update:** nearby spawning, distant object pacing, zone cleanup scans, and water float checks do less redundant CPU work each frame.
- **Update:** terrain, clutter, and split-spawning caches hold far less memory across long multi-biome sessions.

### Neutral Impact
- **Addition:** an optional experimental **Calm-Frame Memory Cleanup Assist** setting (Off by default) runs brief cleanup steps during quiet frames on long exploration sessions.
- **Fixed:** close-range objects stay protected from pop-in throttling on busy frames.
- **Fixed:** interrupted zone cleanups and skill-tree window errors no longer leave stale tracking or stuck UI repaints.

## 4.0.4

### Higher Impact
- **Addition:** minimap save data is now cached when unchanged so character and manual saves skip re-compressing the map (~235–275 ms saved per save) while still saving every exploration and pin change identically.
- **Update:** capped duplicate cosmetic hit effects per frame (configurable via **Max Identical Effects Per Frame**), throttled overlapping slam shockwaves, cached repeated multi-hit weapon affix lookups, and added Ashlands and Hall combat effects to calm-frame warmups.
- **Update:** removed the bulk-restore spike when exiting Halls, extended dungeon room pacing past arrival transitions, paced post-teleport expired grass cleanup, and added calm-frame Blight altar and shrine pre-warming.

### Lower Impact
- **Update:** tightened adjacent-room light and prop visibility during active Hall fights to lower combat draw cost.

### Neutral Impact
- **Fixed:** manual saves from the Escape pause menu always complete immediately, and opening the pause menu during a background auto-save no longer locks keyboard movement.

## 4.0.3

### Higher Impact
- **Update:** Monolith and boss-altar dome visuals and shared shapes are now prepared ahead of time and reused across biomes, dense-forest arena tree clearing and burning-log cleanup spread across frames, and nearby dungeon generation waits while a dome fight is active.
- **Update:** cold-boot treasure-map paper and effect preparation splits into smaller calm-frame steps so initial spawn stays smooth without extending load time.

### Lower Impact
- **Update:** background world auto-saves now re-prepare only individual changed areas instead of whole regions and log a concise session summary on exit.

### Neutral Impact
- **Fixed:** automatically normalizes mismatched particle velocity settings on effects before playback to stop warning bursts during boss-altar summons and gameplay with zero visual change.

## 4.0.2

### Higher Impact
- **Addition:** periodic world auto-saves now prepare gradually across calm frames to prevent large-world save freezes while writing standard Valheim save files (logout and exit saves stay immediate; yields automatically to external save mods).
- **Update:** heavy combat aura and biome enemy texture warmups now spread across smaller calm-frame steps for smoother spawns and biome crossings.

### Neutral Impact
- **Update:** background dungeon room streaming now hands off finished rooms cleanly to HD texture overhaul mods, and direct grass sampling stays active alongside grass and terrain mods whenever their GPU grass option is Off.
- **Update:** startup logging now shows compact single-line stage progress with self-calibrating estimates and live loaded module counts on the main-menu banner.

## 4.0.1

### Neutral Impact
- **Fixed:** non-Raven's Shadow players no longer get stuck in the jump animation when casting Updraft, Lightning Step, Bone Swap, Earth Dive, or Grapnel Bolt, with hardened Gem Board detection on load and gem swaps.**- Thanks to the user . for pointing out this bug, yes his name is a period/fullstop =).**
- **Update:** UI and equipment overhaul mods now pause only Equipment Sheet and tooltip warmups while keeping combat, shader, loot-beam, and audio pre-warming active.
- **Update:** re-enabled background location and dungeon streaming alongside external save mods while keeping save pacing yielded cleanly, and removed duplicate entries from the main-menu coexistence banner.

## 4.0.0

### Higher Impact
- **Addition:** complete standalone world and terrain engine—paced terrain rebuilds with off-thread collision baking, direct grass sampling, non-blocking async and split location and dungeon streaming, zone-border dungeon retention, water material caching, fast zone expiry indexing, Mistlands mist filtering, non-snow biome skips, and rock-collapse coalescing (cutting stutters over 33.3 ms by 89.7% and lifting 1% low FPS by +190.0% in 9-biome tests).
- **Update:** expanded build-scoped combat check skipping to 374 verified checks, added Path of Valheiman 7.5.7 ranged-trail, loot, Monolith, and Blight Mist guards, and time-sliced Equipment Sheet, hotbar, Gem Board, and Character Sheet setup across calm frames.
- **Update:** eliminated duplicate same-frame item tooltip redraws, coalesced redundant layout rebuilds, cached weapon tooltip DPS lookups, and warmed rich tooltips ahead of first hover.

### Lower Impact
- **Update:** switched Halls particle hiding to emitter and renderer visibility and cached per-room light and particle lists, removing recurring 0.5 s spikes and warning bursts in cleared Ashlands Halls.

### Neutral Impact
- **Addition:** native ValheimAVX 1.1.33 coexistence automatically yields 14 overlapping world, terrain, and streaming modules while keeping all Path of Valheiman combat, UI, Monolith, and Halls boosts active (-57.1% lower update overhead than v3.1.1).
- **Update:** verified full compatibility for Valheim 1.0.30–1.0.32 (Unity 6) and Path of Valheiman 7.5.0–7.5.7, and grouped the startup coexistence banner by feature category.

## 3.2.1

### Higher Impact
- **Update:** upgraded split-piece location streaming for large Deep North, Ashlands, Mistlands, and Swamp landmarks with cross-piece reference remapping, multi-level container flattening, single-batch inactive background staging, closest-first budgeted activation, and anti-stacking protection on heavy engine frames.

### Neutral Impact
- **Fixed:** the `[2/8]` startup progress line now accurately reports when ValheimAVX is installed with its streaming and terrain options turned off.

## 3.2.0

### Higher Impact
- **Addition:** non-blocking async and split-piece location and dungeon room streaming spreads oversized landmarks and rooms across frames with save-time flushing and clean unload cancellation (yields automatically to ValheimAVX).
- **Update:** row-sliced procedural Raven furrow textures, capped multi-step combat warmup slices, and moved loot gear-pool and tooltip preparation earlier in post-spawn calm frames so first kills and hovers stay instant.

### Lower Impact
- **Addition:** four standalone CPU speedups—water surface material caching, direct terrain grass ground sampling, fast per-zone expiry indexing, and snapshot-based Mistlands mist particle filtering (each auto-yields to its ValheimAVX counterpart).

### Neutral Impact
- **Fixed:** eliminated missing-location retry storms, repeated warning spam, and world-unload dictionary errors with a session missing-location cache, per-proxy retry cadence, and teardown guard.
- **Fixed:** moved grass-mod overlap checks earlier in startup to prevent pre-menu warnings from grass and terrain overhaul mods, and split individual module labels on the main-menu banner.

## 3.1.1

### Neutral Impact
- **Update:** refined startup overlap checks so passive tracking hooks from other mods no longer cause streaming, dungeon pacing, hit-effect limiting, or enemy cleanup guards to step aside unnecessarily, while keeping full audio mod ownership.
- **Update:** activates standalone scene-cleanup pacing and zone-border dungeon stability automatically if ValheimAVX disables its own scene cleanup for an audio mod, yields grass pacing cleanly to grass overhaul mods, and co-runs Smart Water & Shoreline Refresh with HD texture packs.
- **Update:** removed specific version numbers from in-game settings descriptions so every option stays clear across future updates without changing saved settings.

## 3.1.0

### Higher Impact
- **Update:** eliminated repeated full-assembly scans during startup, cutting mod load time from over a minute down to a few seconds with every boost and coexistence rule intact.

### Neutral Impact
- **Addition:** added an 8-step BepInEx startup progress readout with rough load estimates and actual total load time.
- **Fixed:** stopped the 3D character portrait from appearing behind the compact slot grid when Path of Valheiman's Equipment panel is set to "Cells only, without the character" and skipped portrait setup while compact mode is saved.

## 3.0.0

### Higher Impact
- **Addition:** standalone near-terrain rebuild pacing, distant landscape pacing, and grass regrowth pacing that keep footing and teleports instant.
- **Addition:** full tooltip and hidden 3D portrait pre-warming across calm startup frames for near-instant first inventory opens and item hovers.
- **Update:** replaced Monolith guardian-kill scene scans with direct tracking, sped up dome activation, held post-siege saves until safe pauses, and warmed combat rules, loot pools, and elite icons in the background.
- **Update:** smoother Passive Tree, Mastery, Jewel, and Character Sheet interactions, plus tighter Halls surface blocking, distant landscape suppression, lighting caps, and sealed-room culling.

### Lower Impact
- **Update:** skips idle Blight Mist scans, adapts Buff Strip refresh pacing, and shares one frame budget across standalone streaming and cleanup.

### Neutral Impact
- **Addition:** native ValheimAVX coexistence yields overlapping streaming, terrain, and grass modules automatically while keeping all Path of Valheiman boosts active.
- **Update:** verified Path of Valheiman 7.5.7 and Valheim 1.0.30–1.0.32 support, fixed duplicate ranged projectile trail errors, simplified startup console output, and retired redundant boosts now handled natively by Path of Valheiman (arena clearing, idol physics sync, custom enemy bar pool, Hall biome override, and legacy 6.x micro-guards).

## 2.3.7

### Higher Impact
- **Update:** pre-built and recycled enemy status bars across waves, capped stacked duplicate cosmetic hit effects room-wide, and reduced projectile, dual-wield, and heavy Monolith arena clearing spikes.
- **Update:** sped up Passive Tree opens, moved animated hotbar, minion, and gear-toolbar overlays onto dedicated layers to cut full-HUD redraw stalls, cut open-inventory overhead, and removed the delayed reopen hitch.
- **Update:** expanded main-menu and calm-frame warmups to cover cold lightning, storm, infusion, and sceptre effects and sounds before first use.

### Lower Impact
- **Update:** reduced background gear, quiver, ring, passive-effect, and Hall combat room rendering overhead, cached Hall minimap room lists and tooltip truncation scans, tracked Hall hazard props directly, skipped idle minion HUD refreshes, and skipped surface object sorting inside Halls.

### Neutral Impact
- **Update:** improved water-refresh compatibility with external performance tools and added cleaner progressive startup summaries.

## 2.3.5

### Neutral Impact
- **Update:** the startup console notice now lists each feature that stepped aside and names the mod it yielded to so larger modpacks are easy to review.

## 2.3.4

### Neutral Impact
- **Update:** verified compatibility for Valheim 1.0.32 with zero gameplay changes.
- **Fixed:** Smart Water & Shoreline Refresh now steps aside cleanly if another visual or FPS mod alters depth refreshes, preventing log spam and frame drops.

## 2.3.3

### Higher Impact
- **Update:** trimmed redraw freezes during Craft-to-Passive Tree tab switches and zoom changes, pre-warmed Blight corruption visuals in calm steps, kept recycled enemy bars on the main HUD without extra layout rebuilds, and smoothed multi-hit rock collapses and AoE bursts.

### Lower Impact
- **Update:** reduced idle HUD memory churn.

### Neutral Impact
- **Fixed:** restored smooth idle sway, hover zoom, and drag rotation on the Equipment screen 3D character portrait, and ensured Ascendancy points and nodes load immediately when switching from the Crafting Tree back to the Passive Tree.

## 2.2.0

### Higher Impact
- **Update:** kept Hall and Monolith background-spawn safeguards active alongside ValheimAVX to prevent stutter during heavy runs.

### Neutral Impact
- **Addition:** automatic out-of-the-box coexistence with ValheimAVX 1.1.31 and newer so both mods share work cleanly with no manual setup.
- **Update:** reorganized configuration sections with automatic migration of existing user settings on first launch.

## 2.1.1

### Higher Impact
- **Fixed:** Hall protection now defers off-altitude vanilla sky-interior dungeons (Sunken Crypts, Burial Chambers, Troll Caves, Frost Caves, Infested Mines) while you are inside a Hall and resumes them smoothly when you leave.

### Neutral Impact
- **Fixed:** hardened multiplayer Hall detection across listen servers, split-world groups, and lower simulation distances so hosts inside a Hall never defer unexplored surface locations for teammates exploring elsewhere.
- **Update:** split Hall protection into independent dungeon, spawn, and biome guards so external spawn mods yield only surface spawn suppression while keeping dungeon deferral and biome protection active.

## 2.1.0

### Higher Impact
- **Addition:** universal Hall biome guard pauses once-per-second surface biome polls inside elevated Halls, stopping false biome banners, music flickering, warning spam, and wasted surface biome pre-warming.
- **Update:** moved Path of Valheiman Equipment and Gem UI code warmup to the main-menu background thread and pre-warms slot icons and gem graphics gradually after spawn (auto-standing down for external equipment UI mods).

### Neutral Impact
- **Addition:** added **Auto-Yield on Mod Overlap** (On by default in **01. General**) to run a single startup check on the main menu and step aside only overlapping features, plus a concise main-menu status line mirrored to `BepInEx/LogOutput.log`.

## 2.0.0

### Higher Impact
- **Addition:** Halls distant-room visual culling hides stone-blocked rooms beyond nearby corridors and restores them on approach without touching collisions, enemies, or loot.
- **Addition:** Halls surface guard pauses overworld creature spawns, surface dungeon reloads, and terrain churn beneath sky-high Halls while keeping multiplayer teammates on the surface unaffected.
- **Update:** separated animated overlays and Jewel layers in the Passive Tree so hovering, zooming, and socketing no longer redraw the whole tree, sped up repeat opens, and blocked mid-session menu cleanup pauses.
- **Update:** paced unexplored zone, fortress, and background dungeon room loads (with breathing room after large Deep North halls), kept nearby dungeons loaded across zone borders, held off-screen dungeons and far zones during Monolith sieges, and spread Monolith dome, guardian, arena-clearing, and idol updates across frames.
- **Update:** expanded automatic calm-frame gear, summon, essence, bomb, and unique-item pre-warming scoped to active gear and current biome, and serialized Hall pack-and-launch saves while holding non-critical progress saves out of combat.

### Lower Impact
- **Addition:** skips unnecessary Deep North snow-regeneration checks on terrain chunks outside the Deep North and aligns cleanly with Valheim 1.0.30 background memory cleanup.

### Neutral Impact
- **Update:** full Valheim 1.0.30 and Path of Valheiman 6.0.16 support, upgraded opt-in release-build stutter diagnostics (Off by default), and temporarily paused legacy ValheimAVX cooperation toggles.
- **Fixed:** silenced missing-texture equipment warnings and disabled Hall gate audio log spam, and hardened Plains shield-effect cleanup.

## 1.0.0

### Higher Impact
- **Addition:** initial public release for Valheim 1.0.21 and Path of Valheiman 6.0.10–6.0.15 featuring main-menu code warmup and calm-frame pre-warming for gear, biome enemies, loot, lighting, weather shifts, altars, and short sound effects.
- **Addition:** FPS-adaptive world object loading, solo alternating load/cleanup frames, faster Passive and Craft Tree toggling, minimap spike protection, out-of-combat achievement save pacing, and a cosmetic-only overlapping hit-effect limiter.

### Lower Impact
- **Addition:** build-aware combat skipping for unused skills and weapons, multi-shot stat reuse, smart water and shoreline refresh, repeating world timer spreading, and solo multiplayer poll stand-down.

### Neutral Impact
- **Addition:** optional ValheimAVX cooperation toggles (Off by default) and opt-in combat and general stutter diagnostic loggers.
