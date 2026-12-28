# Design rules

Active design rules that guide Type Omega development, grouped by topic. Only the pack author approves changes to these rules; unapproved ideas live in the public [TypeOmega-Ideas](https://github.com/Type-Omega/TypeOmega-Ideas) repository.

## Progression and scope

- **Current scope is Steam → HV:** Finish, playtest, and polish Steam through HV first; everything after HV (EV, IV+, space expansion, and post-MAX eras) is long-term direction until HV has been played.
- **Feature freeze (D-575)** New features at every tier are on hold until Steam through HV is complete, including the Moon. Bug fixes, testing, translations, documentation and polish continue.
- **No ULV era and no magic:** Progression starts at Primitive (`0.0`) and goes straight to Steam, LV, MV, HV, and beyond; magic mods, survival gates, research trees, and production-quota gates stay out.
- **Single difficulty mode:** Every world uses one fixed balance (maintenance from LV, standard GTCEu recipe and machine settings, 1% catalyst wear, 100,000 world negentropy, extra regeneration above 15 food). There are no world-rule presets.
- **Kardashev progression and meter:** Eras follow the Kardashev scale (`Type 0` = Steam–HV, `Type I` = EV–LuV, `Type II` = ZPM–UHV, `Type III` = UEV–UXV, `Type IV` = OpV–MAX, `Type Ω` = post-MAX). The Kardashev Meter tracks each team's 10-minute average EU/t (`8 EU/t = 0`, `EV = 1`, `ZPM = 2`, `UEV = 3`, `OpV = 4`, linear in `log4(EU/t)` in between, capped by megastructures).
- **Space and planetary access:** Ad Astra handles early planets (the Moon in HV; Mars, Venus, and Mercury in EV+), while later planets and star systems belong to TypeOmega Core. A planet requires one physical visit before unlocking data/fragment automation; Nether access opens after landing on Mars, with heat survival gated by implant tier.
- **Early building and mining:** Players start with FTB Ultimine and pick between Normal and Easy starting tool kits in `0.0`. The personal dimension (ModernSpace, Void/Superflat presets) unlocks in Steam, and early Overworld veins cover quartz, certus, barite, graphite, and base sulfides; ore veins are enlarged to 50–58 blocks at 0.5 density, with infinite bedrock ore and fluid veins.
- **Bees and crops:** Agronomica is archived (its four crops live as Greenhouse recipes in TypeOmega Core). Productive Bees starts at LV with a slow LV Industrial Apiary (clamped at >= 100 ticks per cycle, converting excess overclock into comb multipliers) and grows per tier; each comb opens like in GTNH (Centrifuge, Chemical Reactor Circuit 1 with Type Omega's acid ladder, or Extractor), with an optional Chemical Reactor Circuit 2 assisted-leaching route using `apiary_biosurfactant` (-38% acid, -25% time). Nutrient fluids, stackable durability-free frames (90% recoverable), `Royal Bee` byproducts, deterministic lineage grades (Mk I–III) + cloning, and the EV+ **Apia-Core** dome (O(unique species), 200-tick cycle, positive-only Biodiversity & Symbiosis bonuses, and `colony_data_stick`) keep bees optional, AE2-friendly, and TPS-safe.
- **One pack across Java versions:** Java 17 is the minimum supported version and Java 25 is recommended, using G1/Shenandoah on servers and small clients and generational ZGC on 8 GB+ clients.

## Machines and multiblocks

- **Steam → HV uses existing machines:** No custom chemistry multiblocks are added from Steam through HV (except the HV Rocket Assembler, HV Tokamak, National Dispatch Center, and Cosmodrome); chemistry runs in GTCEu and GTNA machines.
- **Early-game progression gates:** The GTNA Steam Manufacturer is required for early LV components (vacuum tubes, resistors, LV circuits, LV motors, and LV hulls), and single-block machines are cut from tiered family hulls in a Stonecutter.
- **HV Tokamak:** Produces 2 A (D-T) and 4 A (D-He3) of HV per tick across four HV Dynamo Hatches, rather than lump-sum cycles.
- **Massive processing from LV onward:** Large processing multiblocks (such as the Large Furnace, Ore Processing Plant, and Plus factories) follow GTL Enhanced scaling and style traits, with GTNA's Universal Factory using shared-budget scaling (1 parallel at LV up to 128 at UV, capped at 4 threads).
- **Recipe threads and Output Boost:** Recipe threads unlock in Type I via the Thread Hatch (except Steam machines with built-in threads and the capped Universal Factory). Output Boost is available from Type 0 (2× through MV, scaling up to 32× at UHV+) and multiplies EU/t or steam cost by the boost factor.
- **Megastructure rules:** Voltage stops at MAX; post-MAX eras use separate mechanics and resources. Every megastructure has one clear role, an exclusive condition or product, a 65,536 parallel cap, no RNG on main products, no discounts on megastructure parts, and a controller mounted on a fixed phase-1 service deck.
- **Stars and Stellar Chamber:** Stars are team-owned data (one home star plus up to six lit by the Interstellar System Creator). Linked megastructures share the star's manipulation budget via the Stellar Chamber (or run at 25% output on the home star without one).
- **Giant saplings (from GT Not Leisure, with permission):** a Giant Oak Sapling (4 oak saplings + bone meal) grows a 5×5 oak trunk 25–39 blocks tall; the Giant Brickuoia Sapling (7 brick blocks + Giant Oak Sapling + bone meal) grows a brick trunk 50–124 blocks tall with clay leaves. Both grow in the world.
- **Steam pipe (from GTO, with permission):** carries only steam, with no rate limit, straight to every machine on the net, and pulls steam from machines that do not output it. Recipe: steel fluid pipe, lead and zinc foils.

## GTNA

- **Architecture split:** Shared utilities live in TypeOmega Lib, generic machines and large multiblocks live in GTNA, and Type Omega-specific progression, chemistry lines, and megastructures live in TypeOmega Core.
- **GTNA Steam multiblocks:** Match GT: Not Leisure behaviour—recipes scale up to each machine's tier, bronze vs. all-steel parallels step via `[+]/[-]`, and steam overclocking runs 0–4 steps at 2 mB steam per EU.
- **Wireless networks:** GTNA's wireless energy and steam networks operate per FTB team (migrating solo player networks automatically). Wireless steam hatches unlock in the Steam age via the Steam Manufacturer; energy wireless starts in HV with losses and becomes lossless in EV.
- **Nexus Terminal & Engineering Console:** Uses a scan → plan → execute architecture with batched ME extraction, per-tick placement, safe rollback on replacement, disassembly to ME/inventory, saved structures, and family-by-family tier swapping.
- **Universal Pipes & Chargers:** GTNA includes six-tier Universal Pipes (moving both items and fluids) and LV/MV Wireless Chargers covering loaded chunks with an upkeep cost.
- **Optional AE2 graph planner:** Enabled in Type Omega via `ae2GraphPlanner` in `config/gtna/balance/machines.json` to optimize complex craft plans while letting AE2 execute jobs.

## AE2

- **Unlock timing:** Basic AE2 (drives, controller, terminals, autocrafting, and processors in the LV Assembler) unlocks in LV (`0.2`). ExtendedAE parts (Assembler Matrix, large CPUs, extended providers, and P2P) unlock in HV.
- **Clean-room reimplementations:** Tiered ME Interfaces (II–V), Tiered Acceleration Cards (II–V), ME Requestable Input Bus/Hatch, and automatic pattern upload on recipe transfer are implemented from scratch in TypeOmega Core (with the wireless ME network in GTNA), without depending on noncommercial mods.

## Chemistry

- **One real route per base chemical:** Competing GTCEu/GTNA direct shortcuts are removed while ore, distillation, and recycling by-products remain.
- **LV–HV catalytic chemistry:** Reactions without a catalyst still work at 3× duration and 2× EU; catalysts wear into spent forms that regenerate at 90% recovery, and optional closed loops lose 5%.
- **Core lines:**
  - **Steam:** Wood retort and lime/flux chemistry; Coke Oven handles early wood charcoal.
  - **LV–MV:** Chlor-alkali, pig iron → arc steel, Bayer + Hall-Héroult aluminium, Contact sulfuric acid, Haber-Bosch + Ostwald nitric acid, Solvay loop, Pyrolyse Oven wood line, and electrolytic copper refining.
  - **HV–EV:** Syngas → methanol → formaldehyde → phenolic resin, Kroll titanium, borosilicate glass from boric acid, Zip-D (borane + desh) T2 rocket fuel, AOD argon-oxygen stainless steel, spodumene lithium, tungsten via ammonium paratungstate, and lunar rare earths (oxalate route).
- **No infinite water recycling loop:** The infinite water cover cannot be recycled in the Arc Furnace or Macerator.
- **Piston takes any stone:** the plain piston recipe uses the stone crafting tag instead of cobblestone only, like the plate pistons (D-560).

## Recipe viewer

- **NEI Features for JEI:** EMI stays the main viewer; NEI Features for JEI (with JEI 15.59, the newest one that needs no extra library) brings GTNH-style bookmarks and crafting chains and replaces Crafting Chain (D-555, replacing D-257). Productive Bees' nests, hives and incubator are hidden in EMI, since bees live in the GT apiary.
- **AE2 facades hidden:** facades and their recipes are hidden in EMI, as GregTech's already were (D-560).
- **Sophisticated tanks cost plates:** bronze plates for the basic tank, copper/iron/gold/diamond plates for the upgrades (D-561).

## Quests

- **Structure and size:** The historical target was ~650 quests in Type 0 (`0.0`–`0.8` plus a dedicated Chemistry guide tab grouped by production line), with en_us, pt_br, and zh_cn translations.
- **Layout and dependencies:** Chapters read top-to-bottom or follow GTO-style dependency layouts (with `Power Grid`, `Moon`, and `Fusion` as clean dependency trees). Validate the shipped book with `python3 tools/qa_slate_dev.py`; pass `--registry` with a matching export to check item references. Neither check proves survival reachability.
- **Rewards and coins:** Quests grant pick-1-of-3 rewards and era-specific coins (such as Planetary Credits in Type 0) for basic same-tier convenience items—never tier-skipping items. End-of-chapter and megastructure milestones award Trofers trophies.
- **Tools come back unbreakable:** quests that ask for a tool consume it and give the same tool back unbreakable.
- **Historical transition (D-563):** `phoenix_chronicles` (with bundled `PhoenixWiki`) replaced `ftbquests`, `certain_questing_additions`, `better_quest_popup`, and `itemfilters`; the legacy generator emits `config/phoenix_chronicles/`. The current test pack ships **Slate**. Edit `config/slate/quests/`, keep `quests-src/` and all three locales aligned, and follow the [pack contribution guide](https://github.com/Type-Omega/TypeOmega/blob/6c243de2cc4568f4fb56779cb5b1810781a8c8f6/CONTRIBUTING.md). Do not run the legacy generator to update Slate.
- **Corporate humour and planning:** Quest text pairs Monifactory-style explanations with dry corporate humour, and process-line quests include planner tips and flowcharts.

## Art

- **Author's art is preserved:** Never replace the author's pixel art, textures, or custom models without approval.
- **Tooltips and guides:** Multiblock tooltips use TypeOmega Lib's `MultiblockTooltip.builder()` in GTNH style (mechanics, modes, supported hatches, corporate humour line, and mod name—no structure dimensions, pollution line, or `Hold [LSHIFT]` prompt). Pressing `[G]` opens the machine's GuideOmega page.
- **Illustrated recipe screens:** Recipe types use pixel-art backgrounds with integrated slots/tanks in TypeOmega Lib's `ui` module, shared between machine GUIs and EMI.
- **Megastructure rendering and UI:** Megastructure controllers use TypeOmega Lib's `ToolWindow` theme (`OmegaCorp` codes like `OC-II-SLF`), with fixed world blocks and a single GPU mesh for moving parts, ray-traced black holes, and procedural stars.
- **Structure-bound 3D rendering architecture (D-567):** Shared OpenGL state guard, Oculus 1.8.0 deferred depth-blit bridge (`ShaderPackBridge`), and `LocalLightProbe` live in TypeOmega Lib; `conduits.json` optical ribbons run over intact blocks (pilots: *Cryo-Fissile Reactor* and *Matrioshka Brain*), while `TOMM v2` exoskeleton meshes + air-only `TOCV v1` half-voxel collision wrap real structures without hiding chunks, replacing unused `TOMM v1` overlays.
- **3D effect fit and previews (D-568):** Sculpted OBJ meshes and volumetric shaders sit inside or attach to the real multiblock. Building blocks and their collision define the structure, and the controller stays visible and accessible. Approval previews show the actual pattern at block scale, with a block visibility toggle and a controller marker. Check the effect's maximum extent against the available clearance over its full animation. Follow the built silhouette and supports with sculpted geometry. Derive the palette from the structure and design distinctive details that show each machine’s function.
- **Cryo-Fissile Reactor (D-569):** The EV–IV reactor uses a 41×49×42 structure with 22,098 occupied positions including the controller and replaceable casings. Four cooling towers surround a central vessel with moving control rods, four rotating rings and blue Cherenkov light. Existing reactors must be rebuilt. The controller ID and recipes remain unchanged.
- **Multiblock architecture and lighting (D-576)** Use the physical process, approved silhouette and adjacent blocks to choose form and finishes. Palette ratios and feature counts from D-368 are historical references. Dark shells from D-445 apply where the machine calls for them. Existing mounting, access and collision requirements remain in force. Check the exported geometry at rest and in motion. Record offline, JEI, EMI, remote, world and production evidence separately.
- **Hyperstructural Assembly Yard (D-577)** Six radial slipways support travelling welding gantries. The five-phase structure now occupies 44,697 positions within 186 × 31 × 186 blocks. Existing yards require rebuilding. Recipes and capacity are unchanged.
- **Nidavellir Régia (D-578)** Two diagonal braces connect each of the ten outer buttresses to its arch. Phase one gains 16,540 blocks for a total of 543,846 across four phases. Existing R03 builds need the added blocks to form. All previous block positions, ports and compression levels remain unchanged.
- **Automated Stripmine (D-579)** The R05 orbital structure spans 294 × 101 × 45 blocks and has 84,110 positions across five phases. Four braces support each of the three extractors. Existing installations require rebuilding. The planetary surface and rising debris are visual effects and do not modify terrain or recipe outputs.
- **Star Lifter Auréola R1 (D-570):** The five-phase refit spans 283 × 219 × 295 blocks. The controller and its eight hatch positions are built into the static equatorial ring. A TOMM v2 exoskeleton follows the frame, and phase-gated plasma streams trace the stellar extraction and refining stages. Existing Star Lifters need to be rebuilt around the new pattern.
- **Large Furnace tunnel refit (D-572):** The LV Large Furnace has a 17 × 7 × 8 layout with 452 occupied positions, item buses at opposite ends, and a rear service side. The controller ID, smelting recipes, and 64 initial parallels remain unchanged. Existing furnaces must be rebuilt.
- **Type 0 structure refits (D-573):** Tokamak R03 (41 × 28 × 47) upgrades in place from bronze to stainless steel and titanium without moving the controller, foundation, or interfaces. National Dispatch Center R02 is 55 × 22 × 48 and Cosmodrome R02 is 48 × 93 × 43. The render layers preserve the buildable blocks and do not change recipes, power, progression gates, or output rates.
- **Plus factory refits (D-574):** The four MV Plus factories replace the shared hall with a forming press (15 × 11 × 11), precision gantry (15 × 8 × 9), inclined trommel (17 × 11 × 9), and reflux tank (16 × 10 × 9). The compact layouts use MV-accessible blocks and have fewer eligible hatch positions. Controller IDs, recipes, recipe maps, and the parallel formula remain unchanged. Existing Plus factories must be rebuilt; no blocks are migrated automatically.
- **Chapter banners:** Each progression chapter uses a pixel-art era banner and a 16×16 emblem icon derived from it.

## Tooling

- **No KubeJS shipped, none blocked:** all content lives in Java (TypeOmega Core, GTNA). KubeJS is not part of the pack, but nothing prevents players or servers from adding it to modify the pack.
- **Draw Molecules removed:** `moldraw` is excluded from the pack.
- **Signature HV–IV Chemistry, Photonics, Fission & Kardashev Yield Amplifier (D-564):** implemented Option 3 across HV–IV (Fluorine/Optical Silica 5%-loss loop, `CBD-Ω`/`HOG-Ω`/`Hypergolic-IV` fuels, planetary exo-metallurgy for Moon/Mars/Venus, molten-salt PGE, polymer/DMAc loops, `Astralium`/`Aetherium Quiral` IV–LuV bridge, `Exo-SMD` + `Photonic` circuits EV–ZPM, 10 new HV–IV bees, original 9×11×9 `Cryo-Fissile Reactor` (shape superseded by D-569) with PUREX/TBP, Ad Astra cleanup, and exclusive `Kardashev Yield Amplifier` hatches with ≤99% mass conservation replacing GTNA's Output Boost).
- **FTB Ultimine 128 blocks & GregPacks (D-565):** raised `ftbultimine-server.snbt` `max_blocks` to `128` to match D-545 veins, and replaced `sophisticatedbackpacks` with `gregpacks` 0.2.4 while keeping `sophisticatedstorage`.
- **Clean-room GTO performance optimizations (D-566):** kept `Fast Recipe Search 26.8.4` scoped to `vanilla` and left GTCEu `RecipeDB` untouched unless a JFR shows >10% server-thread cost; adopted a clean-room `int[]` inverted resource index in `PlanOmega` (`RecipeIndex`); gated `TypeOmega-Lib` collections on ≥2 real consumers beating `fastutil 8.5.9`; and chose local descriptors over backporting `RegistryLib`.

- **Clean-room plain Java:** Features inspired by other packs are written from scratch in plain Java (no Kotlin, no native code).
- **Mixins before forks:** Prefer mixins over forking upstream mods; only fork if a mixin cannot fix a blocking defect and upstream rejects the fix.
- **Dedicated QA and benchmarking:** GameTest DSL, sweep tests, and performance benchmarks live in `Type-Omega/Omega-QA` (`omegaqa`, dev/CI only). All optimizations must be measured with `perf_bench.py` / `client_bench.py` and remain toggleable.
- **Small files and trilingual key comments:** Keep Java classes under ~500 lines and test classes under ~800 lines. Write `// EN:`, `// PT:`, `// ZH:` comments only at non-obvious rules, balance numbers, or workarounds.
