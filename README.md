# RPG Prototype (Unreal Engine 5 — Blueprints Only)

A modular third-person/first-person **RPG prototype built entirely with Unreal Engine 5 and Blueprints** — no C++ code required.

> **Story behind the project:** I built this project over **6 months** to learn a wide range of tools in **Unreal Engine 5** — from Blueprint programming, AI, UI, animation, Niagara VFX, materials, and spatial audio all the way to landscape creation and level design. Unfortunately, **I lost the original map data because my 3D assets got corrupted**, so this repository extracts and preserves all **408 working, reusable gameplay systems and assets** so they can be explored, learned from, or dropped into a fresh Unreal Engine 5 map.

---

## Showcase

### Demo Highlights

> **[Watch / Download the Full Original Video (`media/rpg.mp4`, 2:35, 23.7 MB)](./media/rpg.mp4)** — full gameplay tour at original quality with audio (footsteps, river ambience, ability SFX, AI chase, all 4 abilities, water movement, and burning decals).

| Pickups & Adversary AI Chase | Air Channel Jump Boost & Roll Landing |
| :---: | :---: |
| ![Ability pickups and AI chase](./media/highlight_ai_pickups.gif) | ![Air channel jump boost and hard landing roll](./media/highlight_air_jump.gif) |

| Torch Light & Critical HP Post-Process | Fireball Cast & Explosion |
| :---: | :---: |
| ![Torch light inside the dark temple with Critical HP vignette](./media/highlight_torch_light.gif) | ![Fireball projectile cast and explosion](./media/highlight_fireball.gif) |

<p align="center">
  <img src="./media/highlight_flamethrower_decals.gif" alt="Flamethrower spawning glowing burning decals" width="520" /><br />
  <sub><b>Flamethrower &amp; Burning Decals</b> — continuous flame stream scorching grass into glowing charcoal decals with Critical HP vignette.</sub>
</p>

### Lost Map Creation Gallery (Sep – Dec 2023)

Even though the original map files were later lost when 3D assets got corrupted, these screenshots preserve how the level evolved over three months — from early landscape blockout to the lush river garden and ancient colonnade temple.

| Early Blockout (Sep 18) | Willow &amp; Hydrangea Path (Oct 14) | Spline River &amp; Colonnade (Dec 6) |
| :---: | :---: | :---: |
| ![Early landscape and pyramids blockout](./media/map_gallery/01_2023-09-18_182050.jpg) | ![Weeping willows over hydrangea path](./media/map_gallery/08_2023-10-14_113810.jpg) | ![Turquoise river leading to the colonnade](./media/map_gallery/26_2023-12-06_150347.jpg) |

| Vaulted Temple Hallway (Nov 28) | Courtyard &amp; Red Cliffs (Dec 5) | Sunset Atmosphere (Dec 10) |
| :---: | :---: | :---: |
| ![Inside the vaulted stone colonnade hallway](./media/map_gallery/20_2023-11-28_222754.jpg) | ![Completed perimeter colonnade enclosing the garden](./media/map_gallery/23_2023-12-05_113635.jpg) | ![Sunset view over the valley and courtyard](./media/map_gallery/27_2023-12-10_152537.jpg) |

<details>
<summary><b>Browse full 27-photo chronological build log (Sep 18 → Dec 10, 2023)</b></summary>
<br />

#### Phase 1 — Terrain, Rocks &amp; First Foliage (September 2023)

| Sep 18 — Landscape &amp; pyramids blockout | Sep 19 — Rocky cave opening | Sep 23 — Rock scatter &amp; wildflowers |
| :---: | :---: | :---: |
| ![Sep 18 landscape blockout](./media/map_gallery/01_2023-09-18_182050.jpg) | ![Sep 19 cave opening](./media/map_gallery/02_2023-09-19_171131.jpg) | ![Sep 23 rock scatter](./media/map_gallery/03_2023-09-23_143731.jpg) |

| Sep 23 — Ground composition pass | Sep 27 — Stone bridge &amp; river foliage | |
| :---: | :---: | :---: |
| ![Sep 23 composition pass](./media/map_gallery/04_2023-09-23_165847.jpg) | ![Sep 27 bridge and foliage](./media/map_gallery/05_2023-09-27_235009.jpg) | |

#### Phase 2 — Garden Paths, Pond &amp; Canyon Pass (October 2023)

| Oct 12 — Gravel path through rocks | Oct 13 — Purple hydrangea flowerbeds | Oct 14 — Weeping willows overhang |
| :---: | :---: | :---: |
| ![Oct 12 gravel path](./media/map_gallery/06_2023-10-12_103708.jpg) | ![Oct 13 hydrangeas](./media/map_gallery/07_2023-10-13_205510.jpg) | ![Oct 14 weeping willows](./media/map_gallery/08_2023-10-14_113810.jpg) |

| Oct 26 — Lily-pad pond &amp; central tree | Oct 26 — Willow walkway view | Oct 28 — Canyon pass &amp; stone well |
| :---: | :---: | :---: |
| ![Oct 26 lily-pad pond](./media/map_gallery/09_2023-10-26_154620.jpg) | ![Oct 26 willow walkway](./media/map_gallery/10_2023-10-26_154849.jpg) | ![Oct 28 canyon well](./media/map_gallery/11_2023-10-28_120748.jpg) |

| Oct 28 — Pond canopy reflections | Oct 28 — Soft daylight garden curve | Oct 28 — Top-down canyon layout |
| :---: | :---: | :---: |
| ![Oct 28 pond reflections](./media/map_gallery/12_2023-10-28_120853.jpg) | ![Oct 28 garden curve](./media/map_gallery/13_2023-10-28_123413.jpg) | ![Oct 28 top-down canyon](./media/map_gallery/14_2023-10-28_142911.jpg) |

#### Phase 3 — Cliffs, Lighting Tests &amp; Temple Architecture (Nov – Dec 2023)

| Nov 7 — Approach to stone bridge | Nov 7 — Distant red cliffs vista | Nov 7 — Warm lighting test |
| :---: | :---: | :---: |
| ![Nov 7 bridge approach](./media/map_gallery/15_2023-11-07_140654.jpg) | ![Nov 7 red cliffs vista](./media/map_gallery/16_2023-11-07_210056.jpg) | ![Nov 7 warm lighting](./media/map_gallery/17_2023-11-07_235143.jpg) |

| Nov 7 — Cool daylight test | Nov 22 — Modular temple kit test | Nov 28 — Vaulted stone hallway |
| :---: | :---: | :---: |
| ![Nov 7 cool lighting](./media/map_gallery/18_2023-11-07_235221.jpg) | ![Nov 22 modular temple kit](./media/map_gallery/19_2023-11-22_171112.jpg) | ![Nov 28 vaulted hallway](./media/map_gallery/20_2023-11-28_222754.jpg) |

| Nov 28 — Arched colonnade shadows | Nov 28 — View from under the arches | Dec 5 — Full perimeter colonnade |
| :---: | :---: | :---: |
| ![Nov 28 colonnade shadows](./media/map_gallery/21_2023-11-28_223005.jpg) | ![Nov 28 arch view](./media/map_gallery/22_2023-11-28_224648.jpg) | ![Dec 5 perimeter colonnade](./media/map_gallery/23_2023-12-05_113635.jpg) |

| Dec 5 — Terrace view over rocky arena | Dec 5 — Flowerbed garden overlook | Dec 6 — Turquoise river &amp; temple |
| :---: | :---: | :---: |
| ![Dec 5 terrace view](./media/map_gallery/24_2023-12-05_151001.jpg) | ![Dec 5 flowerbed overlook](./media/map_gallery/25_2023-12-05_164034.jpg) | ![Dec 6 turquoise river](./media/map_gallery/26_2023-12-06_150347.jpg) |

| Dec 10 — Final sunset lighting test | | |
| :---: | :---: | :---: |
| ![Dec 10 sunset lighting](./media/map_gallery/27_2023-12-10_152537.jpg) | | |

</details>

---

## Implemented Systems

| System | Summary | Key Assets | Documentation |
| :--- | :--- | :--- | :--- |
| **Custom Blueprint Ability System (4 Abilities)** | Pure-Blueprint ability framework (custom — does *not* use Epic's C++ `GameplayAbilities` plugin) supporting *Display Only*, *Single Cast*, *Channel*, and *Summon* modes. Includes **Torch Light**, **Fireball**, **Flamethrower**, and **Air Channel**. | `GamePlayAbility`, `GameplayAbilityFire`, `GameplayAbilityAir`, `BP_FireBall`, `GameplayAbilityPickUp`, `UsesAbilities` | [Ability System](docs/ABILITY_SYSTEM.md) |
| **Aim / Look-At System** | Hold **RMB** to enter Aim View with FOV zoom timeline, upper-body spine/neck/head look-at rotation, arm IK adjustment against nearby walls, and directional casting. | `BP_ThirdPersonCharacter`, `ABP_ThirdPersonCharacter` | [Character & Combat](docs/CHARACTER_AND_COMBAT.md) |
| **Health & Regeneration System** | Damage intake via `ReceiveAnyDamage`, fall damage from vertical impact force, light/medium/heavy grunt cues, brief hit slow-motion (`SetGlobalTimeDilation`), and accelerating regen after a delay. | `BP_ThirdPersonCharacter`, `ABP_ThirdPersonCharacter`, `Grunts1*_Cue` | [Character & Combat](docs/CHARACTER_AND_COMBAT.md) |
| **Critical HP Post-Processing** | Dynamic post-process material driven by `CurrentHealthRatio`, blending radial vignette, greyscale desaturation, and animated lava/vein texture distortion as HP drops. | `M_PostProccessDamage`, `M_PostProccessDamage_Inst` | [Character & Combat](docs/CHARACTER_AND_COMBAT.md) |
| **HP-Based Animation Blending** | Smoothly blends between healthy locomotion (`MM_Idle`, `BS_MM_WalkRun`) and injured locomotion (`InjuredIdle_UE`, `BS_MM_Damaged_WalkRun`) plus damaged walk/run speeds based on health ratio. | `ABP_ThirdPersonCharacter`, `BS_MM_WalkRun`, `BS_MM_Damaged_WalkRun` | [Character & Combat](docs/CHARACTER_AND_COMBAT.md) |
| **RPG Inventory & Hotbar UI** | 25-slot drag-and-drop Ability Inventory (5×5 grid) paired with a 10-slot Hotbar (`1`–`0`). Supports pickups prioritizing hotbar → inventory, swapping, moving between bars, and dynamic slot styling. | `HUD`, `AbilityInventory`, `AbilityHotbar`, `AbilityDrag`, `MyPlayerController` | [Inventory & UI](docs/INVENTORY_AND_UI.md) |
| **Burning Decals** | Ground/surface scorch decals spawned by Flamethrower particles and Fireball explosions. Switches between flammable (charcoal pile + embers) and non-flammable scorch materials and darkens over time with heat intensity. | `FireDecal_BP`, `M_MS_Decal_Material_FireEffect` | [World, Audio & FX](docs/WORLD_AUDIO_AND_FX.md) |
| **Spline-Based River Audio** | Water-spline river actor that sizes an overlap capsule from spline points, repositions the `AudioComponent` to the closest point on the spline each tick, and scales volume/pitch (including upstream adjustment). | `WaterBodyRiver_BP`, `StreamSoundCombined_Cue` | [World, Audio & FX](docs/WORLD_AUDIO_AND_FX.md) |
| **Footstep Audio (Physical Materials)** | Animation-notify footstep & landing traces using 7 configured Physical Surfaces (`ForestFloor`, `Grass`, `Dirt`, `Stone`, `WetDirt`, `Wood`, `Water`) with distinct walk, run, and jump-land sound cues. | `HumanCharacter_BFL`, `ABP_ThirdPersonCharacter`, `*_PM` | [World, Audio & FX](docs/WORLD_AUDIO_AND_FX.md) |
| **Movement in Water** | Line/sphere trace water-depth detection across **5 depth tiers** (puddle, ankle, knee, thigh, full-body submerged/unsubmerged), slowing movement speed and spawning depth-appropriate splash audio & Niagara VFX. | `HumanCharacter_BFL`, `ABP_ThirdPersonCharacter`, `WaterSplash*_NS` | [World, Audio & FX](docs/WORLD_AUDIO_AND_FX.md) |
| **Patrolling / Following AI (Obstacle Jumping)** | Behavior Tree AI with `AIPerception` + line-of-sight polling, random NavMesh patrol, target chasing, airborne target checks, and forward line-trace obstacle jumping. | `AdversaryAIController`, `BP_AdversaryAICharacter`, `BT_AdversaryAI`, `BB_AdversaryAI` | [AI System](docs/AI_SYSTEM.md) |
| **Extras** | First-person / third-person POV toggle, mouse-wheel zoom, hard-landing roll vs. straight-down fall recovery, and a simple trigger teleporter (`BP_teleport`). | `BP_ThirdPersonCharacter`, `ABP_ThirdPersonCharacter`, `BP_teleport` | [Character & Combat](docs/CHARACTER_AND_COMBAT.md) |

> **Note on "GAS":** Throughout the project notes, "GAS" refers to a **custom Blueprint Gameplay Ability System** built from scratch using Blueprint classes, enums, and a Blueprint Interface — *not* Epic Games' C++ `GameplayAbilities` plugin. Zero `/Script/GameplayAbilities` dependencies exist in this repository.

---

## Documentation Breakdown

Because each mechanic has several interconnected Blueprints, materials, audio cues, and animation notifies, the full breakdown is split into focused guides:

1. **[Setup Guide (Latest Unreal Engine 5)](docs/SETUP_GUIDE.md)** — Cloning with Git LFS, opening/upgrading in UE 5.5–5.8+, required plugins, rebuilding a playable test map from scratch, migrating individual systems, and known asset notes.
2. **[Ability System (Custom Blueprint GAS)](docs/ABILITY_SYSTEM.md)** — Class hierarchy, the 4 abilities, casting modes, Niagara User Parameters, pickups, Fireball projectile, and extending with new abilities.
3. **[Character, Aim, Health & Animation](docs/CHARACTER_AND_COMBAT.md)** — Third/first-person cameras, Aim/Look-At IK, health & regen, Critical HP post-process material, HP-driven animation blending, hard landings, and teleport actor.
4. **[RPG Inventory & Hotbar UI](docs/INVENTORY_AND_UI.md)** — Widget hierarchy, drag-and-drop payload/visuals, slot states, and `MyPlayerController` array manipulation logic.
5. **[World, Audio & Visual FX](docs/WORLD_AUDIO_AND_FX.md)** — Physical Material footsteps, 5-tier water movement & splashes, spline-based river audio, and burning decals.
6. **[AI System](docs/AI_SYSTEM.md)** — Behavior Tree diagram, Blackboard keys, perception & LOS timers, NavMesh patrol, airborne checks, and jump-over-obstacles logic.

---

## Quick Start (Latest Unreal Engine 5)

```bash
# 1. Install Git LFS (once per machine)
git lfs install

# 2. Clone the repository (downloads binary .uasset files via LFS)
git clone https://github.com/M-U-T-E/RPG-demo.git
```

1. Right-click `RPG_Prototype.uproject` → **Switch Unreal Engine version...** and choose your installed UE 5 version (**5.8** native; **5.5–5.7** may prompt regarding asset version compatibility since individual packages were last saved in UE 5.6/5.7 and the project targets 5.8).
2. Open `RPG_Prototype.uproject`. Confirm the **Water** plugin is enabled (already set in `.uproject`).
3. Because the original map was lost, create a new level (**File → New Level**) and follow **[docs/SETUP_GUIDE.md](docs/SETUP_GUIDE.md)** to drop in a floor, unbound `PostProcessVolume`, `NavMeshBoundsVolume`, `PlayerStart`, the 4 `GameplayAbilityPickUp` actors, `BP_AdversaryAICharacter`, and `WaterBodyRiver_BP`.
4. Add the actor tag `Player` to your player character instance (or `BP_ThirdPersonCharacter` defaults) so AI perception detects you.
5. Press **Play**! (`BP_ThirdPersonGameMode` is pre-configured as `GlobalDefaultGameMode` in `Config/DefaultEngine.ini`.)

---

## Default Controls

Input is powered by **Enhanced Input** (`Content/ThirdPerson/Input/IMC_Default.uasset`) plus direct key events in `BP_ThirdPersonCharacter`.

| Input | Action |
| :--- | :--- |
| `W` `A` `S` `D` / Arrow Keys / Left Stick | Move |
| Mouse / Right Stick | Look |
| `Space` / Gamepad Bottom Button | Jump |
| `Mouse Wheel Up / Down` | Camera Zoom In / Out (`100`–`600` arm length) |
| `Left Alt` | Walk / Run Toggle (`IA_WalkRunToggle`) |
| `V` | First-Person / Third-Person POV Toggle (`IA_PovToggle`) |
| `Right Mouse Button` (hold) | Aim View (FOV zoom + upper-body look-at) |
| `1` – `9`, `0` | Activate / deactivate Hotbar Slots `0` – `9` |
| `I` | Toggle Ability Inventory (switches Game & UI input mode) |
| `C` / `N` | Prototype/utility key events bound in `BP_ThirdPersonCharacter` |

---

## Repository Structure (Extracted vs. Excluded)

The original local project directory was **~1.99 GB** (628 `Content/` assets plus caches/saved files). To keep this repo clean and usable, **408 verified assets (~623 MB)** were extracted along with `Config/` and `RPG_Prototype.uproject`:

```text
RPG-demo/
├── Config/                         # Engine, Input, Game & Editor settings (7 Physical Surfaces, Water collision profile, Default GameMode)
├── Content/
│   ├── _Core/                      # BP_ThirdPersonCharacter, ABP_ThirdPersonCharacter, MyPlayerController, GameMode, and AI/
│   ├── BlueprintFunctionLibrarys/  # HumanCharacter_BFL (footsteps, landings, water depth & splashes)
│   ├── BlueprintInterfaces/        # UsesAbilities interface
│   ├── Blueprints/                 # Abilities, pickups & icons, BP_FireBall, FireDecal_BP, BP_teleport
│   ├── UI/                         # HUD, AbilityInventory, AbilityHotbar, slots, and drag-and-drop widgets
│   ├── ThirdPerson/                # Enhanced Input actions/context + 7 Physical Materials (*_PM)
│   ├── Sound/                      # River ambience & WaterBodyRiver_BP, ability SFX, footsteps (7 surfaces / 5 water depths), damage grunts
│   ├── Niagara/                    # Torch Light, Fireball, Flamethrower, Air Channel, Explosion, and Water Splash VFX
│   ├── A_Surface_Footstep/         # Water splash Niagara materials & textures
│   ├── MSPresets/                  # Post-process damage material & fire decal material/instances
│   ├── Material/                   # M_EmisiveFloor (used by BP_teleport)
│   ├── InfinityBladeFireLands/     # Fire/lava & burnt grass textures used by damage post-process & decals
│   ├── Megascans/Decals/           # Charcoal Pile 4K decal textures (used by flammable FireDecal instance)
│   ├── StarterContent/             # Only the 9 particle materials/textures referenced by Niagara VFX
│   └── Characters/Mannequins/      # Manny/Quinn meshes, rigs, Mixamo animations, blendspaces, and enemy materials
├── docs/                           # Modular technical documentation
├── media/                          # Demo video (rpg.mp4), 5 highlight GIFs, and 27-photo lost map gallery (map_gallery/)
├── .gitattributes                  # Git LFS tracking for binary Unreal assets
├── .gitignore
├── LICENSE                         # MIT License (for original project Blueprints/docs)
├── RPG_Prototype.uproject
└── README.md
```

**What was intentionally excluded (~1.36 GB saved):**
- `Content/Megascans/Surfaces/` (~1.01 GB) — unused 4K landscape textures tied to the lost map material.
- `Content/Maps/`, `Content/__ExternalActors__/`, `Content/__ExternalObjects__/` (~45.6 MB) — incomplete World Partition map data from the lost level.
- `Content/MSPresets/_M_MS_Garden/` — unused landscape material.
- `Content/StarterContent/Textures/` (`T_MacroVariation`, `T_MacroVariationLight`, `T_Perlin_Noise_M`) (~25.5 MB) — unused by any gameplay/VFX asset.
- `Content/Niagara/GameplayAbilities/Fire/Test_NS` & `LightOfFire_M` (~5.4 MB) — experimental asset depending on the unavailable `NiagaraFluids` plugin.
- `NS_Fire_Flamethower_with_UP_BACKUP` & `NS_Explosion_Base` (~2.9 MB) — unused backup/base copies.
- `DerivedDataCache/`, `Intermediate/`, `Saved/` (~272 MB) — auto-generated Unreal Editor files.

---

## Credits & Acknowledgments

Huge thanks to **[NumenBrothers](https://www.youtube.com/@NumenBrothers/)** for his incredible Unreal Engine 5 tutorial series that guided much of this learning journey:

- Channel: [https://www.youtube.com/@NumenBrothers/](https://www.youtube.com/@NumenBrothers/)
- Tutorial Playlist: [UE5 RPG / Prototype Tutorial Playlist](https://youtube.com/playlist?list=PL8_QdDwbYqgSC8b3iiCuEGCkFmxl5jkOi&si=zU3dLDvQlyKSaf7c)

---

## Licensing Note

- Original Blueprints, documentation, and configuration in this repository are licensed under the **[MIT License](LICENSE)** (`Copyright (c) 2026 mute.`).
- Third-party and Epic-provided content retained for completeness (Unreal Engine Mannequin meshes/rigs, Starter Content particles, Infinity Blade Fire Lands textures, Quixel Megascans decal textures, Mixamo animations, and imported audio cues/SFX) remains subject to its respective provider's license (Epic Games / Fab / Adobe Mixamo / original audio pack terms). If you distribute a commercial product built from this prototype, verify or replace those third-party assets accordingly.
