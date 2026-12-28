<!-- PI_SLIDES_START -->
![What to Expect (Realistic Performance Gains)](https://raw.githubusercontent.com/robinvangrootveld/Pure-Immersion/main/slide_01_what_to_expect.gif)

![Pure Immersion — Core Pillars](https://raw.githubusercontent.com/robinvangrootveld/Pure-Immersion/main/slide_02_mod_application_and_pillars.gif)
<!-- PI_SLIDES_END -->

---

# Pure Immersion

### *Built from the ground-up - a hybrid C# and native C++20, AVX2 & DirectX 11 performance engine for Valheim and Path of Valheiman.*

This is the official successor to **Path of Valheiman Performance Boosts**. **Pure Immersion** is a complete, head-to-toe architectural rebuild. Engineered from bare-metal with one singular goal in mind: **letting you get completely immersed in the Valheim world without ever wondering when the next stutter, hitch, or pop-in is going to break the spell.**

Pure Immersion is built as a **standalone, flagship performance engine**. It delivers sweeping frame-pacing, foliage, streaming, combat, dungeon, audio, and memory breakthroughs to Vanilla Valheim, also automatically unlocking its built-in deep native acceleration when **Path of Valheiman** is installed.

Pure Immersion will not only increase your performance, it also removes pop-in graphics and enhances all lighting and audio. The lighting will really come to life in the evenings and into the night. The audio shines on all outputs, and a pair of headphones will really allow you to get a feel for the audio improvements.

> [!NOTE]
> **Quick Start & Peak Performance Guidance**
> - **Run Standalone for Peak Impact:** Pure Immersion is designed to operate at its full capacity as your **sole performance mod**. Running it standalone avoids unnecessary overlap and lets every bare-metal native module run uncontested.
> - **Zero Setup Required:** Install and play. Pure Immersion defaults to **`Auto`**, automatically tailoring its internal memory and background pacing budgets to your PC—with **zero visual, lighting, draw-distance, or audio downgrades**.
> - **100% Pure Performance — Zero Gameplay Changes:** Never alters Valheim or Path of Valheiman balance, combat math, drop rates, recipes, lighting mood, or saves. Safe to add or remove at any time. Client-side only (works in solo and multiplayer).

---

## System Requirements & Platform Support

> [!WARNING]
> **Windows 64-bit (x64) · DirectX 11 Only**
> Because Pure Immersion executes native x86-64 C++20, AVX2/FMA, WIC, and DirectX 11 code directly alongside Valheim's engine, **it currently supports Windows 64-bit (x64) running DirectX 11 only.**
>
> - **Not Supported (Strictly Incompatible):** Dedicated Servers *(client rendering/runtime mod)*, 32-bit Windows, macOS.
> - **Not Currently Supported (Potential Future Exploration):** Linux / Proton / Steam Deck, Vulkan renderer, VR mods (VHVR).
> - **If you enjoy this on your PC and would like to use it on your handheld device - let me know and I'll see what I can do.**
> - **Linux version is being looked into.**

| Requirement | Supported Version / Details |
| :--- | :--- |
| **Operating System** | Windows 10 / 11 (64-bit x64) |
| **Graphics API** | DirectX 11 *(Valheim's default Windows renderer)* |
| **Valheim** | `1.0.32` (Unity 6) |
| **BepInExPack Valheim** | `5.4.2360` or compatible |
| **Path of Valheiman** | **Optional** — fully verified up to **`7.6.10`** *(Protected by Verified PoV Version Gate; core Valheim engine modules stay 100% active if an untested PoV update releases ahead of alignment)* |

---

## Smart `Auto` Presets — Zero Fidelity Loss

Hardware presets in Pure Immersion **never** turn down your graphics, shadows, lighting, view distance, foliage density, or audio quality. Your graphics menu belongs to you.

Instead, Pure Immersion defaults to **`Auto`**, which reads four simple signals on startup—**your CPU core count, AVX2 support, available system RAM, and GPU VRAM**—to pick the best internal pacing profile (**Tier 1: High Headroom**, **Tier 2: Balanced**, or **Tier 3: Lean**). Once you are in-world, it quietly adjusts background streaming, memory-cache ceilings, and cleanup budgets in real time—giving more breathing room during intense fights and working faster during calm exploration.

* Prefer manual control? Switch anytime in **Gale's Edit Mod Config** or in-game via `F5 -> pi_preset <auto|1|2|3>`.
* `[04. Advanced Overrides]` automatically displays your active preset's real values; toggle `EnableCustomOverrides` on (or adjust a slider in-game) whenever you want to lock your own numbers.
* Want to adjust ground grass density yourself? An **optional, standalone `FoliageDensityScale` slider (`0.0 – 2.0`, default `1.0` Vanilla)** is available separately and is **never** touched by hardware presets.

---

## 4-Layer Auto-Yield — Built to Coexist Cleanly

Modern Valheim modpacks are complex, so Pure Immersion includes an automatic **4-Layer Auto-Yield** system that inspects your loaded mods at startup and steps aside cleanly *only* on the exact subsystem another mod modifies—never disabling the rest of the engine.

> [!NOTE]
> **Layer 1 Native vs. Fallback Layers**
> Auto-Yield makes Pure Immersion as flexible and crash-safe as possible in large modpacks. That said, we strongly encourage running Pure Immersion so that all **Primary (Layer 1) native modules** stay active and uncontested. Where a fallback layer is available, it will still keep your game smoother than vanilla—just not at the full level of the native Layer 1 engine above it.
>
> Check the concise **light-blue status summary** in your BepInEx console once you reach the Main Menu to see at a glance whether all 9 Modules are running uncontested or if another mod caused a specific feature to yield.

---

## Inside the Engine — 9 Native Modules · 50+ Boosts

Every module works together under one shared frame-time governor so background work never stacks into a stutter.

| Module | Scope | What You Feel In-Game |
| :--- | :--- | :--- |
| **Module 0 · Core Runtime & Algebraic Math** | Universal + PoV | Smoother core gameplay, combat math & damage text |
| **Module 1 · Inventory, Sheet & 3D Portrait** | Path of Valheiman | Instant inventory, Character Sheet & smooth 3D Portrait |
| **Module 2 · World & Streaming** | Universal | Stutter-free exploration, terrain & background saves |
| **Module 3 · Skill & Craft Tree GPU** | PoV | Instant Skill & Craft Trees with silky zoom & pan |
| **Module 4 · Combat Spatial, Physics & VFX** | Universal + PoV | Eliminates heavy combat freezes & hit-effect lag |
| **Module 5 · Off-Heap Assets & Search** | Universal + PoV | Faster UI texture loading & instant search with less memory churn |
| **Module 6 · Events, Dungeons & Lights** | Universal + PoV | Smoother dungeons, bosses, events & steadier lighting |
| **Module 7 · Spatial Audio Engine** | Universal | Crisp, unclipped spatial audio & steady ambience |
| **Module 8 · Zero-Pop Foliage Engine** | Universal | Zero grass pop-in at 100% vanilla distance & density |

---

## Configuration & In-Game Commands

Pure Immersion works out of the box with zero tuning. Every setting is organized into **7 clean, numbered sections** inside **Gale's Edit Mod Config** or `BepInEx/config/robin.valheim.pure_immersion.cfg` and clearly tagged with **`[Instant]`**, **`[Next World]`**, or **`[Restart]`**:

1. **`[01. General & Preset]`** — Master `HardwarePreset` (`Auto`, `Tier1–Tier3`) and optional standalone `FoliageDensityScale` (`0.0 – 2.0`, default `1.0`).
2. **`[02. Modules]`** — Individual enable switches for Modules `0–8`.
3. **`[03. Auto-Yield & Failover]`** — Auto-Yield conflict policy, overlap protection, watchdog, and per-module layer modes.
4. **`[04. Advanced Overrides]`** — `EnableCustomOverrides` toggle (`false` default) plus 6 live-synced cache and per-frame ms budget sliders reflecting your active preset's real values.
5. **`[05. Companion Boosts]`** — Master `EnableCompanionBoosts` switch plus individual toggles for under-the-hood companion boosts.
6. **`[06. Path of Valheiman Compatibility]`** — Dedicated **Verified PoV Version Gate** (`AllowUntestedPovVersions = false` default — for the cleanest, uncompromised Path of Valheiman experience, stay on the verified PoV version in Gale until Pure Immersion's aligned update drops).
7. **`[07. Diagnostics]`** — Opt-in developer micro-probe toggle (`false` default = zero overhead).

---

## Share, Feedback & Supporting Ongoing Evolution

> [!TIP]
> **Love How Your Game Feels?**
> If Pure Immersion makes Valheim feel noticeably smoother and lets you (and your friends) stay immersed in the 10th world then **please feel free to share it with others who might benefit from it too.**

* **Support Pure Immersion on Ko-fi:** **[Support on Ko-fi — ko-fi.com/futurefunktrunks](https://ko-fi.com/futurefunktrunks)**
  *Not looking to build a revenue stream here, a tip serves as a great **community signal and data source** showing that players truly value the engineering craft and want ongoing updates, new native engine modules, and future R&D to keep the project evolving.*

* **Community Bug-Hunter Credit:** Anyone who reports a legitimate bug in the mod gets a shout-out (if they'd like and always with their permission!) right next to the fix in the Changelog.
* **Feedback, Questions & Bug Reports:** Reach out directly on Discord — **`@futurefunktrunks`**.

---

## Transparency & License

**How This Mod Is Built:** I design, direct, verify, and orchestrate this project using a range of modern engineering tools, including AI-assisted workflows, backed by live hardware profiling and automated verification suites.

> **License & Permissions — All Rights Reserved**
> Pure Immersion is free for personal play and welcome in any modpack via its official Thunderstore dependency string. The source code, native binaries, and original optimizations are closed-source and may not be reuploaded, redistributed, reverse-engineered, or lifted into other projects without written permission. Building something compatible or interested in collaborating? Reach out first—good ideas travel much further through the front door.
~~~