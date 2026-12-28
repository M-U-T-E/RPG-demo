# Character, Aim, Health & Animation

All player movement, cameras, aiming, health, post-process feedback, and animation state machines live in:
- `Content/_Core/BP_ThirdPersonCharacter.uasset`
- `Content/_Core/ABP_ThirdPersonCharacter.uasset`
- `Content/MSPresets/PostProccessMatrials/M_PostProccessDamage.uasset` & `M_PostProccessDamage_Inst.uasset`
- `Content/Blueprints/BP_teleport.uasset`

---

## 1. Camera Modes & Movement

- **Dual Cameras (`FPP_FollowCamera` / `TPP_FollowCamera`):**
  - `IA_PovToggle` toggles between Third-Person (`TPP_CameraBoom` + `TPP_FollowCamera`) and First-Person (`FPP_FollowCamera`), toggling `bUseControllerRotationYaw` appropriately.
- **Smooth Camera Zoom:**
  - `AI_CameraZoomIn` / `CameraZoomOut` adjust `TPP_CameraBoom.TargetArmLength`, clamped between **`100.0`** and **`600.0`**, scaled by `MouseZoomSensitivity`.
- **Walk / Run Toggle (`IA_WalkRunToggle`):**
  - Switches `CharacterMovement.MaxWalkSpeed` between `BaseWalkSpeed` and `BaseRunSpeed` (or their HP-adjusted damaged variants when injured).

---

## 2. Aim / Look-At System

Holding **Right Mouse Button** activates Aim View (`RightMouseButtonActive = true`, triggering `AimViewToggle`):

1. **FOV Zoom Timeline (`AimViewZoomIn`):**
   - Smoothly interpolates the active camera's Field of View when entering/exiting aim mode.
2. **Upper-Body Spine, Neck & Head Look-At (`ABP_ThirdPersonCharacter`):**
   - `RotationOfCamera` computes `NormalizedDeltaRotator` between the controller rotation and character facing.
   - `SpineRotation` smoothly interpolates via `RInterpTo` (clamped pitch/yaw) and converts to `SpineRotationQuat`.
   - `AnimGraph` applies incremental `Transform (Modify) Bone` rotations across `spine_01` → `spine_05`, `neck_01`, `neck_02`, and `head` (scaled by `1.5×` / `0.8×`), layered via `Layered blend per bone` using the `UpperBody` slot.
3. **Right-Arm Wall-Avoidance IK:**
   - When `RightArmHoldingUp?` is true (e.g., holding a Torch or casting), a `SphereTraceSingle` (radius `20`) projects from the character capsule forward (`+20` to `+120` local X).
   - If blocked by geometry, `RightArmAdjustPosition` pulls the arm back using `Two Bone IK` on `hand_r` so the hand and VFX don't clip straight into walls.
4. **Directional Casting:**
   - While aiming (`RightMouseButtonActive`), projectiles like `BP_FireBall` orient along the player camera's forward vector within a clamped angular cone (`< 60°` yaw delta from character forward).

---

## 3. Health & Regeneration System

Managed in `BP_ThirdPersonCharacter` (`MaxHealth`, `CurrentHealth`, `DamageTaken`, `BaseHealthRegen`, `TimeSpentHealing`, `HealAcceleration`, `HealthRegen`):

- **Receiving Damage (`ReceiveAnyDamage`):**
  - Subtracts incoming `Damage` from `CurrentHealth` and updates `DamageTaken` and `CurrentHealthRatio` (`CurrentHealth / MaxHealth`).
  - Plays **damage grunt vocalization** attached to the `head` socket based on damage severity thresholds:
    - Light: `Grunts1Light_Cue` (`<= 0.4`)
    - Medium: `Grunts1Medium_Cue` (`> 0.4` to `<= 0.7`)
    - Heavy: `Grunts1Heavy_Cue` (`> 0.7`)
  - Briefly slows down time (`SetGlobalTimeDilation(0.15)`) for dramatic impact feedback on damage events before restoring normal speed.
  - Updates the post-process damage material parameter immediately.
  - Starts a **`RetriggerableDelay` (`7.0s`)** before health regeneration kicks in; any new hit resets the timer and clears the active regen timer.
- **Accelerating Regeneration (`IncrementHealthRecovery`):**
  - Runs on a looping timer (`0.0167s`, ~60 Hz).
  - Accumulates `TimeSpentHealing` multiplied by `HealAcceleration` on top of `BaseHealthRegen` so regeneration speeds up smoothly the longer you stay out of danger, clamping at `MaxHealth`.
  - Prints current damage to screen for prototyping/debugging (can be removed for shipping).
- **Fall Damage:**
  - `ABP_ThirdPersonCharacter` tracks `PreviousVelocity` and computes `VerticalImpactForce` on landing.
  - Hard impacts (`>= 1000` / `1500` thresholds) call `ApplyDamage` with `Sqrt`-scaled damage.

---

## 4. Critical HP Post-Processing

- **Material:** `Content/MSPresets/PostProccessMatrials/M_PostProccessDamage.uasset` (domain: `MD_PostProcess`, sampling `PPI_PostProcessInput0`).
- **Visual ingredients inside the shader:**
  - `RadialGradientExponential` vignette mask centered on screen.
  - `Greyscale` desaturation blending toward monochrome as health drops.
  - Animated `T_Fire_Lava` texture (from `InfinityBladeFireLands`) panned with `Time`, `SpeedX`, `SpeedY` and tinted via `TintOfDamageIndicator`.
  - `ExponentialDensity` / `DamageIntensity` / `Intensity` scalar parameters.
- **Runtime binding (`SetPostProcessDynamicMaterialIntance`):**
  - On `BeginPlay`, `BP_ThirdPersonCharacter` creates a `MaterialInstanceDynamic` from `M_PostProccessDamage_Inst`.
  - Calls `GetActorOfClass(PostProcessVolume)` and injects it into `Settings → Weighted Blendables`.
  - As `CurrentHealthRatio` changes (damage or healing), updates the `Intensity` / `DamageIntensity` scalar parameter dynamically.

> **Map requirement:** Your level must contain an **unbound** `PostProcessVolume` (`Infinite Extent (Unbound) = true`).

---

## 5. Animation Blending Based on HP

`ABP_ThirdPersonCharacter` computes `CurrentHealthRatio = CurrentHealth / MaxHealth` and drives **both idle and locomotion** blends:

- **Idle State:** Blends between healthy `MM_Idle` and `InjuredIdle_UE` (Mixamo).
- **Walk / Run State:** Uses a `Two Way Blend` node between:
  - **Healthy:** `BS_MM_WalkRun` (`MM_Walk_InPlace`, `MM_Walk_Fwd`, `MM_Run_Fwd`, `FastRun4UE4_6Steps`)
  - **Damaged:** `BS_MM_Damaged_WalkRun` (`MM_Walk_InPlace`, `MM_Walk_Fwd`, `InjuredRun4UE4_6Steps`, `FastRun4UE4_6Steps`)
- **Movement Speed Scaling:** `BP_ThirdPersonCharacter` also exposes `DamageBasedMaxWalkSpeed` and `DamageBasedMaxRunSpeed` so injured movement slows down to match the hurt animation cycle.

---

## 6. Hard Landing, Control Rig & Extras

- **Basic Foot IK:** `ABP_ThirdPersonCharacter` runs `CR_Mannequin_BasicFootIK` whenever `Should Do IKTrace` (`!IsFalling`) is true.
- **Jump & Falling Pose Adjustments:** Minor bone offsets tweak arms/legs during `MM_Jump` and `MM_Fall_Loop` (and extend arms outward when airborne with the Air ability).
- **Hard Landing Branches:**
  - `HardLandingRoll` (`StandToRoll_UE`) — triggered when falling fast *and* facing aligns with horizontal velocity (`FacingDirectionOfVelocity?`).
  - `HardLandingStraightDown` (`HardLanding_UE`) — triggered on steep straight-down or misaligned high-velocity impacts; temporarily disables input until `AnimNotify_HardLandingRecover` fires.
  - Also supports AI actors via `AIDisableControlInput` / `AIEnableControlInput` (pauses `PathFollowingComponent` & `BrainComponent` during hard landings!).
- **Spellcasting States:** State machine routes `Standing2HMagicAttack04Begin` → `Standing2HMagicAttack04Channel` → `Standing2HMagicAttack04End` for channeled spells (`ChanneledSpell?`, `SpellcastingStandingStill?`).
- **Teleporter (`Content/Blueprints/BP_teleport.uasset`):** Simple trigger box + emissive cube (`M_EmisiveFloor`) that casts overlapping actors to `BP_ThirdPersonCharacter` and teleports them to an exposed `TargetLocation` (offsetting by Z/location).
