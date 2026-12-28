# RPG Inventory & Hotbar UI

The project includes a complete pure-UMG, drag-and-drop **Ability Inventory & Hotbar** system orchestrated by `MyPlayerController`.

---

## 1. Widget & Controller Assets

| Asset | Role |
| :--- | :--- |
| `Content/_Core/MyPlayerController.uasset` | Source of truth for `GameplayAbilityInventory[]`, `GameplayAbilityHotbar[]`, empty-slot lookup, pickups, moves, and swaps |
| `Content/UI/HUD.uasset` | Root viewport widget hosting the Health Bar (`Get_Healthbar_Percent`), HP & Regen text (`Get_lblHealth_Text`, `Get_lblHealthRegen_Text`), `AbilityHotbar`, and toggleable `AbilityInventory` |
| `Content/UI/AbilityHotbar.uasset` | Collects 10 `AbilityHotbarSlot` widgets (`AbilityHotbarSlot_0` – `AbilityHotbarSlot_9`) into `HotbarButtons[]` |
| `Content/UI/AbilityHotbarSlot.uasset` | Displays an ability icon, keyboard key label (`1`–`0`), drag-and-drop handling, and visual states (empty, occupied, active, unavailable, hovered/dragged-over) |
| `Content/UI/AbilityInventory.uasset` | 5×5 grid of **25** `AbilityInventorySlot` widgets (`AbilityInventorySlot` + `_1` through `_24`) into `AbilityInventoryButtons[]`, toggleable via `I` |
| `Content/UI/AbilityInventorySlot.uasset` | Supports `DetectDragIfPressed`, `OnDragDetected`, `OnDragEnter`, `OnDragLeave`, and drop resolution |
| `Content/UI/AbilityDrag.uasset` | `DragDropOperation` payload carrying the dragged `GamePlayAbility` reference, slot index, and origin (hotbar vs. inventory) |
| `Content/UI/DragedAbility.uasset` | Lightweight cursor preview widget displaying `DragedImage` while dragging |

---

## 2. Opening & Using the Inventory

- Pressing **`I`** in `BP_ThirdPersonCharacter` toggles `AbilityInventory.InventoryVisible` between `Visible` and `Hidden` (via `FlipFlop`):
  - When **open:** calls `SetInputMode_GameAndUIEx` and enables `bShowMouseCursor = true`.
  - When **closed:** (via `I` or `ClickedToCloseAbilityInventory`) restores `SetInputMode_GameOnly` and hides the cursor.
- Pressing keys **`1`–`9`, `0`** activates or deactivates the corresponding slot (`0`–`9`) on `AbilityHotbar`.

---

## 3. Data Flow in `MyPlayerController`

### Picking Up an Ability
1. `HotbarCheck` calls `FindEmptyHotbarSlot` → if `HasHotbarSpace?` is true, `PickUpAbilityOnHotbar` assigns the spawned `GamePlayAbility` into `GameplayAbilityHotbar[Index]` and updates the matching `AbilityHotbarSlot` icon & style.
2. Otherwise, `InventoryCheck` calls `FindEmptyInventorySlot` → if `HasInventorySpace?` is true, `PickUpAbilityOnInventory` stores it in `GameplayAbilityInventory[Index]` and updates the `AbilityInventorySlot`.

### Moving & Swapping (Drag-and-Drop)

`MyPlayerController` keeps the logical Blueprint arrays and the visual widget icons cleanly separated into matched pairs of functions:

| Operation | Ability Array Function | Icon / Style Sync Function |
| :--- | :--- | :--- |
| Within Hotbar | `MoveAbilityWithinHotbar` | `MoveImageWithinHotbar` |
| Within Inventory | `MoveAbilityWithinInventory` | `MoveImageWithinInventory` |
| Hotbar → Inventory | `MoveAbilityFromHotbarToInventory` | `MoveImageFromHotbarToInventory` |
| Inventory → Hotbar | `MoveAbilityFromInventoryToHotbar` | `MoveImageFromInventoryToHotbar` |

Each function supports both **moving into an empty slot** and **swapping two occupied slots** (using `LocalSwapping?`, `LocallTemporaryGameplayAbility`, and `LocalTemporaryAbilityImage`).

---

## 4. Visual Slot States

Both `AbilityHotbarSlot` and `AbilityInventorySlot` expose editable Slate `ButtonStyle` / color properties:
- `EmptyAbilityStyle` + `NoAbilityColor`
- `AbilityStyle` (occupied, idle)
- `ActivatedAbilityStyle` (currently equipped/active on hotbar)
- `CanNotActivateStyle` / `CanNotActivateStyleNoAbility` (temporarily locked, e.g., mid-cast or incompatible state)
- `DraggedOverStyle` (highlight feedback during drag hover)

---

## 5. Adapting in Latest UE5

- To expand inventory capacity beyond 25 slots, duplicate `AbilityInventorySlot_*` inside `AbilityInventory`'s `UniformGridPanel`, add them to the `AbilityInventoryButtons` array in `Construct`, and update their `SlotIndex` values.
- If you want to replace the debug/prototype `HUD` progress bar bindings (`Get_Healthbar_Percent`, etc.) with event-driven updates for better performance in larger games, bind to a Dispatcher on `BP_ThirdPersonCharacter` whenever `CurrentHealth` changes.
- Remember to keep `CommonButtonAcceptKeyHandling` safe; no `CommonUI` widgets are required by these UMG Blueprints.
