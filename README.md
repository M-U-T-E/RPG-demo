# RPG Prototype (Unreal Engine 5 — Blueprints Only)

A modular third-person/first-person **RPG prototype built entirely with Unreal Engine 5 and Blueprints** — no C++ code required.

> **Story behind the project:** I built this project over **6 months** to learn a wide range of tools in **Unreal Engine 5** — from Blueprint programming, AI, UI, animation, Niagara VFX, materials, and spatial audio all the way to landscape creation and level design. Unfortunately, **I lost the original map data because my 3D assets got corrupted**, so this repository extracts and preserves all **408 working, reusable gameplay systems and assets** so they can be explored, learned from, or dropped into a fresh Unreal Engine 5 map.

---

## Showcase

> *Demo video and screenshots coming soon.*

### Demo Video

<!-- Replace with your YouTube/MP4 link or drag-and-drop video on GitHub -->
> _[ Placeholder — demo video will be added here ]_

### Screenshots

| Gameplay & Abilities | Aim System & Critical HP |
| :---: | :---: |
| _[ Screenshot placeholder ]_ | _[ Screenshot placeholder ]_ |

| Inventory & Hotbar | AI, Water & Decals |
| :---: | :---: |
| _[ Screenshot placeholder ]_ | _[ Screenshot placeholder ]_ |

<!-- Drop assets inside the ./media/ folder and reference them like: ![Fireball](./media/fireball.png) -->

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
├── media/                          # Reserved for showcase video and screenshots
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
