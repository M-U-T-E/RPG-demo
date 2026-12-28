# Ability System (Custom Blueprint GAS)

> **Important clarification:** This project's "GAS" is a **custom pure-Blueprint Ability System** built from scratch using Blueprint classes, enums, and a Blueprint Interface — it does **not** use Epic Games' C++ `GameplayAbilities` plugin.

---

## 1. Architecture Overview

```mermaid
flowchart TD
    Pickup["GameplayAbilityPickUp<br/>(World Actor)"] -->|"OnComponentBeginOverlap<br/>UsesAbilities.PickUpAbility"| Char["BP_ThirdPersonCharacter"]
    Char -->|"Stores in Hotbar (10) / Inventory (25)"| PC["MyPlayerController"]
    Pickup -->|"SpawnGamplayAbility()"| Base["GamePlayAbility<br/>(Base Actor)"]
    Base --> Fire["GameplayAbilityFire"]
    Base --> Air["GameplayAbilityAir"]
    Fire -->|"SingleCast"| FB["BP_FireBall<br/>(Projectile + Explosion)"]
    Fire -->|"Channel particles"| Decal["FireDecal_BP"]
    FB -->|"OnHit / Explode"| Decal
    Base --- Types["GamePlayAbilityTypes<br/>(Fire, Water, Earth, Air)"]
    Base --- How["HowGameplayAbilityIsUsed<br/>(DisplayOnly, SingleCast, Channel, Summon)"]
```

### Core Assets

| Asset Path | Role |
| :--- | :--- |
| `Content/Blueprints/GameplayAbilities/GamePlayAbilityTypes.uasset` | Enum defining elemental categories: `Fire`, `Water`, `Earth`, `Air` *(plus an unused trailing slot)* |
| `Content/Blueprints/GameplayAbilities/HowGameplayAbilityIsUsed.uasset` | Enum defining usage modes: `DisplayOnly`, `SingleCast`, `Channel`, `Summon` |
| `Content/BlueprintInterfaces/UsesAbilities.uasset` | Blueprint Interface with `PickUpAbility(AbilityPickUpActorReference)` implemented by `BP_ThirdPersonCharacter` and `BP_AdversaryAICharacter` |
| `Content/Blueprints/GameplayAbilities/GamePlayAbility.uasset` | Base Actor holding `AbilityType`, `HowGameplayAbilityIsUsed`, `Intensity`, `PrimaryNiagaraSystem`, `GameplayAbilityIcon`, `AbleToBeActivatedOrDeactivated?`, and references to `BP_ThirdPersonCharacter` & `ABP_ThirdPersonCharacter`. Dispatches `ActivateAbility`, `DeactivateAbility`, and `ActivatePrimaryAbilityEffect` to child classes. |
| `Content/Blueprints/GameplayAbilities/GameplayAbilityFire.uasset` | Implements all Fire-type modes (Torch Light, Fireball, Flamethrower), montage casting, `ReceiveParticleData` decal spawning, and dynamic audio scaling |
| `Content/Blueprints/GameplayAbilities/GameplayAbilityAir.uasset` | Implements Air Channel VFX/audio (`AirChannel_Cue`), Niagara resets, and movement speed/jump boost integration |
| `Content/Blueprints/GameplayAbilityPickUps/GameplayAbilityPickUp.uasset` | World pickup actor with `PickUpSphereCollision`, display `NiagaraComponent`, and `SpawnGamplayAbility` factory function |
| `Content/Blueprints/SpawnedFromAbilities/BP_FireBall.uasset` | Physics/impulse-driven Fireball projectile with aging, velocity alignment, explosion timeline, point light fade, `NS_Explosion_WithUP`, and decal placement |

---

## 2. The 4 Implemented Abilities

| Ability | `AbilityType` | Usage Mode | Visual FX (Display / Active) | Audio | Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Torch Light** | `Fire` | `DisplayOnly` | `TorchLight_NS` | — | Attaches to `hand_rSocket` and raises the right arm (`RightArmHoldingUp?`) as a handheld light source. |
| **Fireball** | `Fire` | `SingleCast` | `NS_Fire_FireBallBase` / `NS_Fire_FireBall_with_UP` + `NS_Explosion_WithUP` | `FireballCast1`, `Fireball1_Cue`, `FireBall1_Explosion_Cue` | Plays `1HSideThrow_Montage`, spawns `BP_FireBall` on anim notify, launches it toward camera/control forward vector, ages over time (scaling intensity/pitch/volume), explodes on hit with radial decal traces. |
| **Flamethrower** | `Fire` | `Channel` | `NS_Fire_FlamethowerBase` / `NS_Fire_Flamethower_with_UP` | `FlameThrowerChannel_Cue` | Freezes ground movement (`MOVE_None`), enters channeled casting state in AnimBP (`ChanneledSpell?`, `SpellcastingStandingStill?`), emits continuous Niagara stream, scales audio via `EffectIntensity` anim curve, and handles `ReceiveParticleData` callbacks to spawn/darken `FireDecal_BP` where flames hit surfaces. |
| **Air Channel** | `Air` | `Channel` | `NS_Air_Channel_Base` / `NS_Air_Channel_Base_With_UP` | `AirChannel_Cue` | Channels wind/air VFX from the character's hands (`hand_lSocket` / `hand_rSocket`), drives movement speed & jump boost via `AssessAirAbilitySpeedBoost` / `DecrementAirAbilityEffect` (lowers gravity scale from `1.75` to `0.3` while active!). |

*(Notice the `*_with_UP` naming convention stands for **Niagara systems with User Parameters**, such as `Intensity`, `SpawnParticles`, and `user.BPCommunication`, allowing Blueprint logic to modulate VFX dynamically at runtime.)*

---

## 3. Casting & Activation Flow

1. **Pickup:** Player overlaps `GameplayAbilityPickUp` → `UsesAbilities.PickUpAbility` fires on `BP_ThirdPersonCharacter`.
2. **Storage:** `MyPlayerController` checks `HotbarCheck` (`HasSpace?`) first, falling back to `InventoryCheck`. If space is found, `SpawnGamplayAbility()` spawns the matching `GamePlayAbility` child actor (`GameplayAbilityFire` or `GameplayAbilityAir`), attaches it to the character's `pelvis` socket, stores its reference & icon, and destroys the world pickup.
3. **Activation (Hotbar keys `1`–`0`):**
   - `AbilityExistsInHotbarSlot?` verifies a valid ability exists.
   - `AbilityCanBeActivatedOrDeactivated?` ensures the ability isn't blocked (e.g., locked mid-cast or incompatible while falling — air abilities allow special handling when airborne).
   - If another hotbar slot is active, `DeactivateActiveAbility` cleans it up first, or queues `KeyboardButtonPendingActivation` until `AnimNotify_EndSpellRestore` finishes the current montage/channel.
4. **Effect Trigger (Anim Notifies):**
   - `AnimNotify_ActivateMainAbilityEffect` (in `ABP_ThirdPersonCharacter`) invokes `ActivatePrimaryAbilityEffect(Channeled?)`.
   - `AnimNotify_EndSpellRestore` restores `MOVE_Walking`, clears casting flags, resets the hotbar slot style, and activates any queued ability key press.

---

## 4. `BP_FireBall` Projectile Lifecycle

- **Spawn (`BeginPlay`):** Sets `OriginalIntensity`, starts looping `AgeFireBall` timer (`0.05s`), applies physics impulse along `Direction` scaled by `Intensity`, and begins playing `FireballSound` with randomized start time.
- **Flight (`Tick`):** Runs `AlignCapsuleComponentBasedOnMovement` (rotates smoothly toward velocity vector via `FindLookAtRotation` + `RInterpTo`) and updates pitch/volume from remaining `Intensity`.
- **Impact (`OnComponentHit`):**
  - Disables collision and physics simulation.
  - Spawns `NS_Explosion_WithUP` at impact location.
  - Plays `FireballExplosion` Timeline (drives `FireballLight` intensity fade and `FireBall1_Explosion_Cue` volume).
  - Performs a loop of `LineTraceSingle` calls around random unit vectors to spawn/darken `FireDecal_BP` scorch marks across nearby geometry.
  - Destroys itself after the explosion completes.

---

## 5. Extending with a New Ability (e.g., Water or Earth)

`GamePlayAbilityTypes` already includes **`Water`** and **`Earth`** placeholders, and `HowGameplayAbilityIsUsed` already includes **`Summon`**:

1. Create a new Blueprint child of `GamePlayAbility` (e.g., `GameplayAbilityWater`).
2. Add custom `ActivateWaterAbility` / `DeactivateWaterAbility` / `ActivatePrimaryWaterAbilityEffect` events.
3. In `GamePlayAbility`, extend the `Switch on GamePlayAbilityTypes` nodes to cast and dispatch to your new child class.
4. In `GameplayAbilityPickUp.SpawnGamplayAbility`, add the matching branch to the `Switch on GamePlayAbilityTypes`.
5. Place a `GameplayAbilityPickUp` in your map with your new `AbilityType`, `HowGameplayAbilityIsUsed`, icon texture, and Niagara system(s).
