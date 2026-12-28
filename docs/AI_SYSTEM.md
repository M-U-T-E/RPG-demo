# AI System (Patrol, Chase & Obstacle Jumping)

All AI logic lives under `Content/_Core/AI/` and reuses `ABP_ThirdPersonCharacter` and the `UsesAbilities` interface so enemy characters share the same locomotion, hard landings, footsteps, water splashes, and future ability pickups as the player.

---

## 1. Assets

| Asset | Role |
| :--- | :--- |
| `Content/_Core/AI/BP_AdversaryAICharacter.uasset` | Enemy character (uses `MI_EnemyManny_01` / `MI_EnemeyManny_02`, `ABP_ThirdPersonCharacter`, implements `UsesAbilities`) |
| `Content/_Core/AI/AdversaryAIController.uasset` | Runs `BT_AdversaryAI` on possess, handles `AIPerception` for the `Player` tag, manages LOS timer |
| `Content/_Core/AI/BB_AdversaryAI.uasset` | Blackboard data asset |
| `Content/_Core/AI/BT_AdversaryAI.uasset` | Behavior Tree controlling Chase vs. Patrol |
| `Content/_Core/AI/BTTasks/BTTask_SelectPatrolLocation.uasset` | Picks a random reachable point on the NavMesh within `PatrolRadius` |
| `Content/_Core/AI/BTDecorator/BTDecorator_TargetInAir.uasset` | Checks whether the target's `ABP_ThirdPersonCharacter.IsFalling` is true |
| `Content/_Core/AI/BTDecorator/BTDecorator_TargetNotInAir.uasset` | Inverse check (target is grounded) |

---

## 2. Blackboard Keys (`BB_AdversaryAI`)

| Key Name | Type | Purpose |
| :--- | :--- | :--- |
| `SelfActor` | Object (`Actor`) | Built-in self reference |
| `Current_Target` | Object (`Actor`) | Perceived player actor (`ActorHasTag("Player")`) |
| `Current_Target_HasLineOfSight` | Bool | Updated by `AdversaryAIController` via `HasLineOfSight` & `LineOfSightTimer` |
| `Current_MovementGoalLocation_WithoutATarget` | Vector | Next NavMesh patrol point chosen by `BTTask_SelectPatrolLocation` |

---

## 3. Behavior Tree Flow (`BT_AdversaryAI`)

```mermaid
flowchart TD
    Root["Adversasy_AI_Root"] --> Sel["Selector"]
    Sel -->|"Current_Target_HasLineOfSight Is Set<br/>(FlowAbort: Both / LowerPriority)"| Chase["Sequence: Chases Target"]
    Sel -->|"Fallback"| Patrol["Sequence: Patrol"]
    Chase --> AirCheck["TargetInAir / TargetNotInAir Decorators"]
    Chase --> MoveTarget["BTTask_MoveTo (Current_Target)"]
    Patrol --> PickPt["BTTask_SelectPatrolLocation<br/>(K2_GetRandomReachablePointInRadius)"]
    Patrol --> MovePt["BTTask_MoveTo<br/>(Current_MovementGoalLocation_WithoutATarget)"]
```

---

## 4. Perception & Line-of-Sight Tracking

In `AdversaryAIController`:
1. **`OnPossess`:** Calls `RunBehaviorTree(BT_AdversaryAI)`.
2. **`OnTargetPerceptionUpdated` (`AIPerception`):**
   - Verifies `ActorHasTag("Player")` AND `Stimulus.SuccessfullySensed`.
   - Sets `Current_Target` and `Current_Target_HasLineOfSight = true` on the Blackboard, clearing any pending loss-of-sight timer.
   - When sight is lost, starts a timer (`LineOfSightTimer`) to call `ClearSensedTarget` after a grace period so the AI doesn't snap back to patrol the instant you duck behind a tree.

*(Make sure your player character has the `Player` Actor Tag — see [Setup Guide](SETUP_GUIDE.md#4-recreating-a-playable-test-map).)*

---

## 5. Jumping Over Obstacles

Implemented in `BP_AdversaryAICharacter` via **`JumpCheck`**, **`JumpAndMovmentCheck`**, and **`ContinuesLineOfSight`**:

- Periodically fires forward `LineTraceSingle` checks ahead of the AI (using capsule transform offsets) when moving toward either `Current_Target` or `Current_MovementGoalLocation_WithoutATarget`.
- If a low obstacle blocks its path while moving horizontally (`VSizeXY`), it invokes `Character.Jump()` to clear the obstacle without requiring custom `NavLinkProxy` actors on every ledge!
- Also performs **`TargetInAirCheck`** / **`TargetLineOfSightCheck`** so it tracks whether the player is jumping/airborne.
- **Hard Landing Safety:** Shares `ABP_ThirdPersonCharacter`'s landing logic — on heavy falls, `AIDisableControlInput` pauses `PathFollowingComponent` and `BrainComponent` during the landing/recovery animation, then `AIEnableControlInput` resumes chasing/patrolling cleanly.

---

## 6. Using the AI in Latest UE5

1. Ensure your map has a **`NavMeshBoundsVolume`** covering the playable terrain (rebuild navigation if static meshes move; check with **`P`** in the viewport).
2. Add the **`Player`** tag to `BP_ThirdPersonCharacter` Class Defaults → Tags (or the placed player actor).
3. Drag `BP_AdversaryAICharacter` onto the NavMesh.
4. *(Tip for UE 5.5–5.8+)*: You can adjust perception sight radius/peripheral vision angle inside `AdversaryAIController → AIPerception → Senses Config`, and adjust `PatrolRadius` inside `BTTask_SelectPatrolLocation`.
5. If upgrading to Unreal's newer **StateTree** workflow later, you can reuse `BP_AdversaryAICharacter`, `JumpCheck`, and the `AIPerception` setup while swapping only the Behavior Tree brain.
