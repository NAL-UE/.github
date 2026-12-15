# Neural Agent Ledger (NAL-DIGITAL)

> **Open-Core Unreal Engine 5.9 World Simulation, AI-Native Authoring & Modular Gameplay Ecosystem**

[![Unreal Engine](https://img.shields.io/badge/Unreal_Engine-5.9-0E1128?logo=unrealengine)](https://www.unrealengine.com/)
[![Public Repos](https://img.shields.io/badge/UE_5.9_Plugins-52_Public_Repos-blue)](https://github.com/orgs/NAL-DIGITAL/repositories)
[![Automated Tests](https://img.shields.io/badge/Headless_Tests-1,597%2F1,597_Passing-brightgreen)](https://github.com/NAL-DIGITAL/UEWorldsCore/blob/main/Docs/TESTING.md)
[![Shipping](https://img.shields.io/badge/Win64_Shipping-Verified-brightgreen)](https://github.com/NAL-DIGITAL/UEWorldsCore)

Welcome to **NAL-DIGITAL** — the engineering organization behind **NALWorlds**, a tag-based, text-native (`*.uworld.json`) universal world simulator for **Unreal Engine 5.9**.

We maintain our open-core C++20 gameplay SDK, standalone modular mechanics plugins, developer tooling, and **48+ Unreal Engine 5.9-compatible open-source plugin forks** right here on GitHub — completely free for games, mods, education, and research.

---

## Core Open-Source Plugins

| Plugin | License | Highlights |
|---|---|---|
| **[UEWorldsCore](https://github.com/NAL-DIGITAL/UEWorldsCore)** | Apache 2.0 + Commons Clause | **Flagship SDK (27 modules, ~283K LOC)**: `*.uworld.json` Worlds-as-Text (`SchemaVersion = 2`, logical `uw:*` aliases, Style Bible), **Native UE 5.9 MCP Toolset** (`UWCreatorToolset`), hardened Lua sandbox (`uw.*` + deterministic PRNG + `LUA_MASKCOUNT` quotas), **~2,933 3-axis GameplayTags**, 32 signal-wired primitives, GAS combat, inventory, economy, AI/Mass, ecology, destruction, and UE 5.9 Iris replication guide. |
| **[UWMechanics](https://github.com/NAL-DIGITAL/UWMechanics)** | Apache 2.0 | **7 standalone gameplay mechanic modules** (depend only on `UEWorldsCore`): `UWTargeting` (lock-on), `UWLogicSolver` (randomizer completability solver), `UWSchedules` (time loops + NPC timetables), `UWPlatformFighter` (knockback/DI/shield), `UWPlatformer` (coyote/jump buffer/ledge grab), `UWRacing` (laps/items/ghosts), and `UWProcessor` (programmable assembly VM primitive). |
| **[UWInteraction](https://github.com/NAL-DIGITAL/UWInteraction)** | Apache 2.0 | Trace-based Instigator/Target interaction component framework for UE 5.9. |
| **[UWDevTools](https://github.com/NAL-DIGITAL/UWDevTools)** | Apache 2.0 | Dev-only runtime debug windows (`F1`) powered by Cog ImGui + live `NALWorlds.Primitives` bidirectional signal-wiring inspector (compiled out of Shipping). |

---

## What Makes Our UE 5.9 Stack Different

- **Worlds-as-Text (`*.uworld.json`)**: Author, diff, grep, and merge Unreal worlds in plain UTF-8 JSON with nested `documentRef` prefabs, `uw:*` logical aliases, and a **World Style Bible** for style-consistent AI authoring.
- **Native UE 5.9 MCP (`UWCreatorToolset`)**: Connects directly to UE 5.9's built-in `ModelContextProtocol` (`127.0.0.1:8000/mcp`) alongside Epic's native Editor Toolsets — letting AI coding agents list/validate worlds, resolve `uw:*` aliases, query our 3-axis `UW.*` tag ontology, and inspect live signal graphs.
- **Hardened UGC Scripting**: Preemptive Lua bytecode instruction quotas (`while true do end` aborts in ~15 ms), memory caps, spawn rate-limiting, reflection allowlists, and deterministic `uw.seed()` / `uw.random()` replay.
- **Zero-Cycle, Shipping-Verified C++20**: Zero circular UBT dependencies, zero deprecated `StructUtils` warnings, verified against both `Win64 Editor` and monolithic `Win64 Shipping` on UE 5.9.0.

---

## Curated Unreal Engine 5.9 Community Forks (48 Repos)

Upgraded and verified against **Unreal Engine 5.9** (`BuildSettingsVersion.V8`, `Unreal5_9` include order):

- **Locomotion, Physics & Avatars**: [ALS](https://github.com/NAL-DIGITAL/ALS) *(UE 5.9 + Shipping fixes)* · [ALSXT](https://github.com/NAL-DIGITAL/ALSXT) *(no `StructUtils`)* · [KawaiiPhysics](https://github.com/NAL-DIGITAL/KawaiiPhysics) · [VRM4U](https://github.com/NAL-DIGITAL/VRM4U) · [VRExpansionPlugin](https://github.com/NAL-DIGITAL/VRExpansionPlugin)
- **Procedural Worlds, Terrain & Runtime Meshes**: [PCGExtendedToolkit](https://github.com/NAL-DIGITAL/PCGExtendedToolkit) *(5.9)* · [VoxelPlugin](https://github.com/NAL-DIGITAL/VoxelPlugin) *(Material IR 5.9 fix)* · [ProceduralDungeon](https://github.com/NAL-DIGITAL/ProceduralDungeon) *(3.9.4)* · [RealtimeMeshComponent](https://github.com/NAL-DIGITAL/RealtimeMeshComponent) · [glTFRuntime](https://github.com/NAL-DIGITAL/glTFRuntime) · [Procedural-Cities](https://github.com/NAL-DIGITAL/Procedural-Cities)
- **Scripting, Narrative, AI & MCP**: [VibeUE](https://github.com/NAL-DIGITAL/VibeUE) *(UE 5.9)* · [FlowGraph](https://github.com/NAL-DIGITAL/FlowGraph) *(v2.5)* · [Inkpot](https://github.com/NAL-DIGITAL/Inkpot) · [LuaMachine](https://github.com/NAL-DIGITAL/LuaMachine) · [ReasonablePlanningAI](https://github.com/NAL-DIGITAL/ReasonablePlanningAI) · [Cog](https://github.com/NAL-DIGITAL/Cog) *(Shipping fix)* · [JSBSimFlightDynamicsModel](https://github.com/NAL-DIGITAL/JSBSimFlightDynamicsModel)
- **UI, Utilities & Modular Frameworks**: [LGUI](https://github.com/NAL-DIGITAL/LGUI) *(UE 5.9)* · [OpenUnrealUtilities](https://github.com/NAL-DIGITAL/OpenUnrealUtilities) · [UE5MultiplayerChatPlugin](https://github.com/NAL-DIGITAL/UE5MultiplayerChatPlugin) · [ThermoForge](https://github.com/NAL-DIGITAL/ThermoForge) · [MGDynamicNavigation](https://github.com/NAL-DIGITAL/MGDynamicNavigation) · [Lyra Extracted Plugins](https://github.com/orgs/NAL-DIGITAL/repositories?q=Lyra) *(7 repos)* · [Modular Gameplay Plugins](https://github.com/orgs/NAL-DIGITAL/repositories?q=Modular) *(6 repos)*

---

## Start Exploring

1. **Read the Core SDK Docs**: [UEWorldsCore README](https://github.com/NAL-DIGITAL/UEWorldsCore#readme) · [Tag Taxonomy (~2,933 tags)](https://github.com/NAL-DIGITAL/UEWorldsCore/blob/main/Docs/TAG_TAXONOMY.md) · [Worlds-as-Text](https://github.com/NAL-DIGITAL/UEWorldsCore/blob/main/Docs/WORLD_TEXT.md) · [UE 5.9 Iris Setup](https://github.com/NAL-DIGITAL/UEWorldsCore/blob/main/Docs/IRIS_REPLICATION.md)
2. **Try a Standalone Plugin First**: Drop [UWMechanics](https://github.com/NAL-DIGITAL/UWMechanics) or [UWInteraction](https://github.com/NAL-DIGITAL/UWInteraction) into your UE 5.9 project.
3. **Contribute**: Issues, bug reports, and pull requests are welcome across all public repositories!
