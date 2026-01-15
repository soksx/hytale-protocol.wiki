# Enum Types

**Version:** 2026.01.13-50e69c385

This page documents all enum types used in the protocol.

## Asseteditor

### AssetEditorEditorType

| Value | Name |
|-------|------|
| 0 | `None` |
| 1 | `Text` |
| 2 | `JsonSource` |
| 3 | `JsonConfig` |
| 4 | `Model` |
| 5 | `Texture` |
| 6 | `Animation` |

### AssetEditorFileTree

| Value | Name |
|-------|------|
| 0 | `Server` |
| 1 | `Common` |

### AssetEditorPopupNotificationType

| Value | Name |
|-------|------|
| 0 | `Info` |
| 1 | `Success` |
| 2 | `Error` |
| 3 | `Warning` |

### JsonUpdateType

| Value | Name |
|-------|------|
| 0 | `SetProperty` |
| 1 | `InsertProperty` |
| 2 | `RemoveProperty` |

### WriteUpdateType

| Value | Name |
|-------|------|
| 0 | `Add` |
| 1 | `Update` |
| 2 | `Remove` |

## Buildertools

### Axis

| Value | Name |
|-------|------|
| 0 | `X` |
| 1 | `Y` |
| 2 | `Z` |

### BrushAxis

| Value | Name |
|-------|------|
| 0 | `None` |
| 1 | `Auto` |
| 2 | `X` |
| 3 | `Y` |
| 4 | `Z` |

### BrushOrigin

| Value | Name |
|-------|------|
| 0 | `Center` |
| 1 | `Bottom` |
| 2 | `Top` |

### BrushShape

| Value | Name |
|-------|------|
| 0 | `Cube` |
| 1 | `Sphere` |
| 2 | `Cylinder` |
| 3 | `Cone` |
| 4 | `InvertedCone` |
| 5 | `Pyramid` |
| 6 | `InvertedPyramid` |
| 7 | `Dome` |
| 8 | `InvertedDome` |
| 9 | `Diamond` |
| 10 | `Torus` |

### BuilderToolAction

| Value | Name |
|-------|------|
| 0 | `SelectionPosition1` |
| 1 | `SelectionPosition2` |
| 2 | `SelectionCopy` |
| 3 | `HistoryUndo` |
| 4 | `HistoryRedo` |
| 5 | `ActivateToolMode` |
| 6 | `DeactivateToolMode` |

### BuilderToolArgGroup

| Value | Name |
|-------|------|
| 0 | `Tool` |
| 1 | `Brush` |

### BuilderToolArgType

| Value | Name |
|-------|------|
| 0 | `Bool` |
| 1 | `Float` |
| 2 | `Int` |
| 3 | `String` |
| 4 | `Block` |
| 5 | `Mask` |
| 6 | `BrushShape` |
| 7 | `BrushOrigin` |
| 8 | `BrushAxis` |
| 9 | `Rotation` |
| 10 | `Option` |

### EntityToolAction

| Value | Name |
|-------|------|
| 0 | `Remove` |
| 1 | `Clone` |
| 2 | `Freeze` |

## Connection

### ClientType

| Value | Name |
|-------|------|
| 0 | `Game` |
| 1 | `Editor` |

### DisconnectType

| Value | Name |
|-------|------|
| 0 | `Disconnect` |
| 1 | `Crash` |

### PongType

| Value | Name |
|-------|------|
| 0 | `Raw` |
| 1 | `Direct` |
| 2 | `Tick` |

## Interface

### ChatTagType

| Value | Name |
|-------|------|
| 0 | `Item` |

### ChatType

| Value | Name |
|-------|------|
| 0 | `Chat` |

### CustomPageEventType

| Value | Name |
|-------|------|
| 0 | `Acknowledge` |
| 1 | `Data` |
| 2 | `Dismiss` |

### CustomPageLifetime

| Value | Name |
|-------|------|
| 0 | `CantClose` |
| 1 | `CanDismiss` |
| 2 | `CanDismissOrCloseThroughInteraction` |

### CustomUICommandType

| Value | Name |
|-------|------|
| 0 | `Append` |
| 1 | `AppendInline` |
| 2 | `InsertBefore` |
| 3 | `InsertBeforeInline` |
| 4 | `Remove` |
| 5 | `Set` |
| 6 | `Clear` |

### CustomUIEventBindingType

| Value | Name |
|-------|------|
| 0 | `Activating` |
| 1 | `RightClicking` |
| 2 | `DoubleClicking` |
| 3 | `MouseEntered` |
| 4 | `MouseExited` |
| 5 | `ValueChanged` |
| 6 | `ElementReordered` |
| 7 | `Validating` |
| 8 | `Dismissing` |
| 9 | `FocusGained` |
| 10 | `FocusLost` |
| 11 | `KeyDown` |
| 12 | `MouseButtonReleased` |
| 13 | `SlotClicking` |
| 14 | `SlotDoubleClicking` |
| 15 | `SlotMouseEntered` |
| 16 | `SlotMouseExited` |
| 17 | `DragCancelled` |
| 18 | `Dropped` |
| 19 | `SlotMouseDragCompleted` |
| 20 | `SlotMouseDragExited` |
| 21 | `SlotClickReleaseWhileDragging` |
| 22 | `SlotClickPressWhileDragging` |
| 23 | `SelectedTabChanged` |

### HudComponent

| Value | Name |
|-------|------|
| 0 | `Hotbar` |
| 1 | `StatusIcons` |
| 2 | `Reticle` |
| 3 | `Chat` |
| 4 | `Requests` |
| 5 | `Notifications` |
| 6 | `KillFeed` |
| 7 | `InputBindings` |
| 8 | `PlayerList` |
| 9 | `EventTitle` |
| 10 | `Compass` |
| 11 | `ObjectivePanel` |
| 12 | `PortalPanel` |
| 13 | `BuilderToolsLegend` |
| 14 | `Speedometer` |
| 15 | `UtilitySlotSelector` |
| 16 | `BlockVariantSelector` |
| 17 | `BuilderToolsMaterialSlotSelector` |
| 18 | `Stamina` |
| 19 | `AmmoIndicator` |
| 20 | `Health` |
| 21 | `Mana` |
| 22 | `Oxygen` |
| 23 | `Sleep` |

### NotificationStyle

| Value | Name |
|-------|------|
| 0 | `Default` |
| 1 | `Danger` |
| 2 | `Warning` |
| 3 | `Success` |

### Page

| Value | Name |
|-------|------|
| 0 | `None` |
| 1 | `Bench` |
| 2 | `Inventory` |
| 3 | `ToolsSettings` |
| 4 | `Map` |
| 5 | `MachinimaEditor` |
| 6 | `ContentCreation` |
| 7 | `Custom` |

## Machinima

### SceneUpdateType

| Value | Name |
|-------|------|
| 0 | `Update` |
| 1 | `Play` |
| 2 | `Stop` |
| 3 | `Frame` |
| 4 | `Save` |

## Serveraccess

### Access

| Value | Name |
|-------|------|
| 0 | `Private` |
| 1 | `LAN` |
| 2 | `Friend` |
| 3 | `Open` |

## Setup

### ClientFeature

| Value | Name |
|-------|------|
| 0 | `SplitVelocity` |
| 1 | `Mantling` |
| 2 | `SprintForce` |
| 3 | `CrouchSlide` |
| 4 | `SafetyRoll` |
| 5 | `DisplayHealthBars` |
| 6 | `DisplayCombatText` |

## Window

### WindowType

| Value | Name |
|-------|------|
| 0 | `Container` |
| 1 | `PocketCrafting` |
| 2 | `BasicCrafting` |
| 3 | `DiagramCrafting` |
| 4 | `StructuralCrafting` |
| 5 | `Processing` |
| 6 | `Memories` |

## World

### PaletteType

| Value | Name |
|-------|------|
| 0 | `Empty` |
| 1 | `HalfByte` |
| 2 | `Byte` |
| 3 | `Short` |

### RotationAxis

| Value | Name |
|-------|------|
| 0 | `X` |
| 1 | `Y` |
| 2 | `Z` |

### RotationDirection

| Value | Name |
|-------|------|
| 0 | `Positive` |
| 1 | `Negative` |

---
[Back to Home](Version-2026.01.13-50e69c385-Home)