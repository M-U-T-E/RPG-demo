# Setup Guide (Latest Unreal Engine 5)

This guide covers opening the extracted project in the **latest Unreal Engine 5 (5.5–5.8+)**, recreating a playable test map (since the original map data was lost), and migrating individual systems into your own UE5 project.

---

## 1. Prerequisites

- **Git** and **[Git LFS](https://git-lfs.com/)** installed (all `.uasset` and `.umap` binaries are tracked via Git LFS).
- **Unreal Engine 5.8** (recommended — matches `EngineAssociation: "5.8"` in `RPG_Prototype.uproject`).
  - Individual Blueprint packages were last saved in UE 5.6/5.7 and the project configuration targets UE 5.8. Opening in an older version (e.g., 5.4 or earlier) is **not supported** for serialized binary `.uasset` files. Opening in **5.8+** (or newer UE5 releases) works via normal in-place upgrade.

---

## 2. Clone & Open the Project

```bash
git lfs install
git clone https://github.com/M-U-T-E/RPG-demo.git
cd RPG-demo
```

Verify that Git LFS downloaded the real assets (not tiny pointer text files):

```bash
git lfs ls-files | head
```

If any files look like small text pointers (~130 bytes), run:

```bash
git lfs pull
```

Then double-click `RPG_Prototype.uproject` (or right-click → **Switch Unreal Engine version...** to select your installed UE 5.8+ build). First launch will compile shaders and regenerate `DerivedDataCache/`, `Intermediate/`, and `Saved/`.

### Required Plugins

| Plugin | Status in `.uproject` | Purpose |
| :--- | :--- | :--- |
| **Water** | Enabled | Powers `WaterBodyRiver_BP` and the `WaterBodyCollision` collision profile |
| **ModelingToolsEditorMode** | Enabled (Editor-only) | Optional editor modeling helpers |
| **Enhanced Input** | Built-in (default in UE5) | Drives `IMC_Default` and `IA_*` actions |
| **Niagara** | Built-in (default in UE5) | Powers all 4 abilities, explosions, and water splashes |
| **Control Rig** | Built-in (default in UE5) | Powers `CR_Mannequin_BasicFootIK` in `ABP_ThirdPersonCharacter` |

*(Unused plugins from the original project — `LiveLink`, `LiveLinkControlRig`, and `AppleARKitFaceSupport` — were trimmed from `.uproject`.)*

---

## 3. Project Settings Already Included

`Config/DefaultEngine.ini` already configures:

- **Default GameMode:** `GlobalDefaultGameMode=/Game/_Core/BP_ThirdPersonGameMode.BP_ThirdPersonGameMode_C` (sets `BP_ThirdPersonCharacter` and `MyPlayerController`).
- **7 Physical Surfaces** (`[/Script/Engine.PhysicsSettings]`):
  - `SurfaceType1`: `ForestFloor`
  - `SurfaceType2`: `Grass`
  - `SurfaceType3`: `Dirt`
  - `SurfaceType4`: `Stone`
  - `SurfaceType5`: `WetDirt`
  - `SurfaceType6`: `Wood`
  - `SurfaceType7`: `Water`
- **Water Collision Profile:** `WaterBodyCollision` (`QueryOnly`, overlaps Pawn/WorldDynamic/PhysicsBody/Vehicle/Destructible, ignores Visibility/Camera).
- **Enhanced Input Defaults:** `EnhancedPlayerInput` and `EnhancedInputComponent` in `Config/DefaultInput.ini`.
- **Rendering:** Lumen GI (`r.DynamicGlobalIlluminationMethod=1`), Lumen Reflections (`r.ReflectionMethod=1`), Virtual Shadow Maps (`r.Shadow.Virtual.Enable=1`), Distance Fields, DX12 SM6 on Windows.

*(Stale `GameDefaultMap`/`EditorStartupMap` entries pointing to the deleted `/Game/Maps/test.test` map were removed so the editor opens cleanly without a missing-map error.)*

---

## 4. Recreating a Playable Test Map

Because the original map was lost when 3D assets became corrupted, follow these steps to test every system in a fresh level:

1. **Create a new level:** **File → New Level → Basic** (or **Open World** if you want to sculpt a Landscape with a river).
2. **Add a `PlayerStart`** and verify **World Settings → GameMode Override** is set to `BP_ThirdPersonGameMode` (or `None` to inherit `GlobalDefaultGameMode`).
3. **Tag the Player for AI Perception:**
   - Open `Content/_Core/BP_ThirdPersonCharacter`.
   - Select **Class Defaults** → search **Tags** → add `Player` to **Actor → Tags**.
   - *(This matches `ActorHasTag("Player")` inside `AdversaryAIController`.)*
4. **Add an unbound `PostProcessVolume` (Critical HP Effect):**
   - Drag a **Post Process Volume** into the level.
   - Check **Infinite Extent (Unbound)** (`bUnbound = true`).
   - `BP_ThirdPersonCharacter` calls `GetActorOfClass(PostProcessVolume)` and injects a dynamic instance of `M_PostProccessDamage_Inst` at runtime.
   - *Tip:* If using World Partition (Open World template), make sure your `PostProcessVolume` does not hold direct references to spatially loaded actors (this prevents MapCheck errors).
5. **Set up Ground Physical Materials (Footsteps & Decals):**
   - Create simple floor meshes/platforms (or Landscape Paint Layers) and assign the included Physical Materials from `Content/ThirdPerson/Maps/ThirdPersonMap_sharedassets/`:
     - `ForestFloor_PM`, `Grass_PM`, `Dirt_PM`, `Stone_PM`, `WetDirt_PM`, `Wood_PM`, `Water_PM`.
   - For **Burning Decals**, check which `PhysicalSurface` types are flagged flammable vs. non-flammable inside `FireDecal_BP` (e.g., Wood/Grass/ForestFloor vs. Stone/Dirt).
6. **Place the 4 Ability Pickups (`GameplayAbilityPickUp`):**
   - Drag 4 instances of `Content/Blueprints/GameplayAbilityPickUps/GameplayAbilityPickUp` into the level and configure their exposed details:

   | Ability | `AbilityType` | `HowGameplayAbilityIsUsed` | `AbilityIcon` | `NiagaraSystemDisplay` | `AbilityPrimaryNiagaraSystem` |
   | :--- | :--- | :--- | :--- | :--- | :--- |
   | **Torch Light** | `Fire` | `DisplayOnly` | `TorchLight_Icon` | `TorchLight_NS` | `TorchLight_NS` |
   | **Fireball** | `Fire` | `SingleCast` | `Fireball_Icon` | `NS_Fire_FireBallBase` | `NS_Fire_FireBall_with_UP` |
   | **Flamethrower** | `Fire` | `Channel` | `Flamethrower_Icon` | `NS_Fire_FlamethowerBase` | `NS_Fire_Flamethower_with_UP` |
   | **Air Channel** | `Air` | `Channel` | `AirAbilityChannel_Icon` | `NS_Air_Channel_Base` | `NS_Air_Channel_Base_With_UP` |

   *(You can also adjust `Intensity` per pickup to control flame/sound/damage scale.)*
7. **Place a River (`WaterBodyRiver_BP`):**
   - Drag `Content/Sound/Ambience/River/WaterBodyRiver_BP` into a Landscape-enabled level (Water plugin requires a Landscape with Edit Layers enabled for automatic carving, or adjust spline points manually).
   - Assign `StreamSoundCombined_Cue` (and a `SoundAttenuation` asset if desired, such as `AmbienceBinaural3000`).
   - Tune `AttenuationDistance`, `RiverTwistiness`, and `AdjustUpStream?` in the Details panel.
   - Ensure water surfaces use `Water_PM` and/or the `WaterBodyCollision` profile so `ABP_ThirdPersonCharacter`'s traces detect depth correctly.
8. **Place the AI & NavMesh:**
   - Drag a **`NavMeshBoundsVolume`** over your playable area (press **`P`** in the viewport to verify green navigation coverage).
   - Place one or more instances of `Content/_Core/AI/BP_AdversaryAICharacter` on the NavMesh, plus a few low blocks/obstacles to test its forward line-trace obstacle jumping.
9. **Optional Teleporter:**
   - Drag `Content/Blueprints/BP_teleport` into the map and set its exposed `TargetLocation` vector (plus `NewLocation` if applicable).
10. **Save the map** (e.g., `/Game/Maps/DemoMap`) and set it as **Editor Startup Map** and **Game Default Map** under **Project Settings → Maps & Modes**.

---

## 5. Migrating Individual Systems into Another UE5 Project

If you want to pull only specific mechanics into an existing UE5 project:

1. Open this project in UE5, right-click the root Blueprint/asset in the Content Browser, and choose **Asset Actions → Migrate...** (Unreal automatically gathers dependencies).
2. Point the destination to your target project's `Content/` folder.
3. **Copy required config entries** from `Config/DefaultEngine.ini` into your target project:
   - The 7 `+PhysicalSurfaces=(...)` lines (keep the exact `SurfaceType1`–`SurfaceType7` indices so `FireDecal_BP` and `HumanCharacter_BFL` switch nodes match!).
   - The `WaterBodyCollision` profile if migrating `WaterBodyRiver_BP` / water movement.
4. **Enable required plugins** (`Water`, `EnhancedInput`, `Niagara`, `ControlRig`).

---

## 6. Known Pre-Existing Asset Notes

During extraction, a binary reference audit verified all **408 assets** and flagged only 3 minor pre-existing warnings:

1. **`M_Splash_Refract` → `T_Splash`:** `Content/A_Surface_Footstep/Niagara_FX/Materials/M_Splash_Refract` references `/Game/A_Surface_Footstep/Niagara_FX/Textures/T_Splash`, whereas the texture on disk is named `T_Splash_1`. `T_Splash_1` is included in this repo — if the material warns about a missing texture, simply reassign its texture sample node to `T_Splash_1` inside the Material Editor.
2. **Legacy Mannequin Pose Paths:** Several default UE Mannequin pose assets (`Manny_*_pose`, `Quinn_*_pose`) retain soft references to `/Game/Characters/Heroes/Mannequin/Meshes/SKM_Manny` / `SKM_Quinn` from Epic's original template layout. They are harmless in editor; the active meshes live under `Content/Characters/Mannequins/Meshes/`.
3. **Torch Light `Test_NS` Excluded:** One placed pickup instance in the lost map referenced `Test_NS`, an experimental fluid-sim Niagara system that depended on the unavailable `NiagaraFluids` plugin (producing ~40 LoadErrors in the original editor log). Use `TorchLight_NS` for Torch Light instead — `Test_NS` and `LightOfFire_M` were intentionally excluded to keep the extracted repo clean.
