# World, Audio & Visual FX

This guide covers the four environmental immersion systems: **Physical Material Footsteps**, **Water Movement & Splashes**, **Spline-Based River Audio**, and **Burning Decals**.

---

## 1. Footstep Audio (Physical Materials)

### Configured Physical Surfaces (`Config/DefaultEngine.ini`)

| Enum Slot | Surface Name | Physical Material Asset (`Content/ThirdPerson/Maps/ThirdPersonMap_sharedassets/`) | Sound Cue Folder (`Content/Sound/Human/Footsteps/`) |
| :--- | :--- | :--- | :--- |
| `SurfaceType1` | `ForestFloor` | `ForestFloor_PM` | `ForestFloor/` (Walk, Run, JumpLand) |
| `SurfaceType2` | `Grass` | `Grass_PM` | `Grass/` (Walk, Run, JumpLand) |
| `SurfaceType3` | `Dirt` | `Dirt_PM` | `PathsDirtGravel/` (Walk, Run, JumpLand) |
| `SurfaceType4` | `Stone` | `Stone_PM` | `RockStone/` (Walk, Run, JumpLand) |
| `SurfaceType5` | `WetDirt` | `WetDirt_PM` | `WetDirt/` (Walk, Run, JumpLand) |
| `SurfaceType6` | `Wood` | `Wood_PM` | `Wood/` (Walk, Run, JumpLand) |
| `SurfaceType7` | `Water` | `Water_PM` | `Water/` (5 depth tiers — see below!) |

*(Two attenuation presets are also included: `FootstepSoftSurfaceAttenuation` and `FootstepHardSurfaceAttenuation`.)*

### How It Works
1. Walk, run, and landing animations trigger Anim Notifies:
   - `AnimNotify_l_foot_plant`
   - `AnimNotify_r_foot_plant`
   - `AnimNotify_JumpLandRight` (plus Tick-checked left foot jump-land effects)
2. `ABP_ThirdPersonCharacter` fires downward sphere traces (`FootstepSphereTraceByChannelLeft`, `...Right`, `...LeftShort`, `...LeftLong`) to sample the surface's `PhysicalMaterial` and impact point.
3. Calls static helpers inside **`Content/BlueprintFunctionLibrarys/Pawn/Human/HumanCharacter_BFL.uasset`**:
   - `FootstepSound(ImpactLocation, ImpactPhysicalMaterial, MovementGroundSpeed)`
   - `JumpLandSound(...)`
   - `SlidingFootstepSound(...)`
4. `HumanCharacter_BFL` selects the appropriate walk, run, or jump-land `SoundCue` based on `PhysicalMaterial` and ground speed, with randomized pitch/volume modulation.

---

## 2. Movement in Water & Depth-Based Splashes

`ABP_ThirdPersonCharacter` performs additional profile-based line traces (`FootstepLineTraceByProfileLeft` / `...Right` against `WaterBodyCollision` / checking `Water_PM`) and `UnderwaterCheck`:

1. **Speed Scaling (`UpdateSpeedInWater` / `RestoreNormalSpeed`):**
   - Computes water depth relative to the character's capsule/feet and dampens `MaxWalkSpeed` smoothly (clamped) as water deepens.
   - Restores normal `BaseWalkSpeed` / `BaseRunSpeed` (or HP-adjusted speeds) when exiting water.
2. **5 Depth Tiers of Audio (`Content/Sound/Human/Footsteps/Water/`):**

   | Tier | Folder | Cues |
   | :--- | :--- | :--- |
   | Depth 1 | `Depth1_Puddle/` | Shallow Walk, Run, JumpLand |
   | Depth 2 | `Depth2_AnkleLevel/` | Medium Walk, Run, JumpLand |
   | Depth 3 | `Depth3_KneeLevel/` | Deep Walk, JumpLand |
   | Depth 4 | `Depth4_ThighLevel/` | MegaDeep Walk, JumpLand |
   | Depth 5 | `Depth5_FullBody/` | FullBody NotSubmerged, Submerged |

3. **Splash Niagara VFX (`Content/Niagara/ImpactEffects/Water/`):**
   - `WaterSplashSmallest_NS` — light footsteps / shallow water.
   - `WaterSplashLargest_NS` — heavy jumps / deep impacts.
   - `WaterSplashWithVariables_NS` — parameterized splash scaled by `MovementSpeed` and `WaterDepth` (built with materials/textures under `Content/A_Surface_Footstep/`).
   - *Note:* If `M_Splash_Refract` warns about missing `T_Splash`, reassign its texture parameter to `T_Splash_1` (see [Setup Guide](SETUP_GUIDE.md#6-known-pre-existing-asset-notes)).

---

## 3. Spline-Based River Sound

Asset: `Content/Sound/Ambience/River/WaterBodyRiver_BP.uasset` (inherits from UE's Water plugin river actor) + `StreamSoundCombined_Cue` (mixing `StreamSound1` & `StreamSound2`).

### Construction Script (`SetCollisionCapsule`)
- Reads `RiverSoundCue`, `RiverSoundAttenuation`, `AttenuationDistance`, and `RiverTwistiness`.
- Samples the `SplineComp` endpoints (`GetLocationAtSplinePoint`) and interpolates the midpoint (`VLerp`).
- Rotates (`FindLookAtRotation` + 90° offset) and resizes `CapsuleCollision` (`SetCapsuleHalfHeight`, `SetCapsuleRadius`) to wrap the river's audible zone automatically around the spline.

### Runtime Tracking (`EventTick` → `UpdateSoundByLocation`)
1. When `BP_ThirdPersonCharacter` enters `CapsuleCollision`, `RiverAudio` starts playing `StreamSoundCombined_Cue` at a randomized start time and sets `AllowTickActions = true` (turns off on `EndOverlap` to avoid wasting CPU when far from water).
2. Each tick while overlapping:
   - Calls `SplineComp.FindLocationClosestToWorldLocation` using the player pawn's world location.
   - Moves `RiverAudio` to that closest spline point so the 3D river ambience smoothly follows the player along winding bends.
   - Scales **volume** (`FClamp` `0.05`–`1.0`) and **pitch** (`0.8`–`5.0` multiplier range) from distance and optional `AdjustUpStream?` upstream/downstream weighting.

---

## 4. Burning Decals

Assets:
- `Content/Blueprints/Decals/FireDecal_BP.uasset`
- `Content/MSPresets/M_MS_Decal_Material/M_MS_Decal_Material_FireEffect.uasset`
- `M_MS_Decal_Material_FireEffect_Inst_FlammMable.uasset` (uses 4K `T_Charcoal_Pile_sl0omjd_4K_D` & `_N` + `T_Fire_Burnt_Grass_E` / `T_Fire_Lava`)
- `M_MS_Decal_Material_FireEffect_Inst_nonFlammMable.uasset` (uses `MSTextures/Black` + `BaseFlattenNormalMap` for clean scorch/soot without charcoal geometry)

### How It Works
1. **Spawning:**
   - **Flamethrower (`GameplayAbilityFire`):** Listens to Niagara's `ReceiveParticleData` callback, line-traces from each particle hit onto geometry, checks `HitResult.PhysMat`, and spawns `FireDecal_BP` (passing `SurfaceTypeDecalIsOn`) oriented to `MakeRotFromZ(ImpactNormal)`.
   - **Fireball (`BP_FireBall`):** On explosion impact, shoots a loop of random-direction line traces outward to stamp scorch decals across nearby ground/walls.
2. **Flammable vs. Non-Flammable Selection:**
   - `FireDecal_BP` inspects `SurfaceTypeDecalIsOn` (`SurfaceType1`–`SurfaceType7`) and assigns either `DecalMaterialFlammable` or `DecalMaterialNonFlammable` as a dynamic decal material instance.
3. **Dynamic Darkening (`DarkenDecal`):**
   - Repeated flame hits or higher `FireIntensity` call `DarkenDecal(FireIntensity)` on existing nearby decals (instead of infinitely stacking new decals), updating scalar parameters to intensify soot/opacity and smoldering glow!
