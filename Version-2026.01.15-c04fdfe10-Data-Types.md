# Data Types

**Version:** 2026.01.15-c04fdfe10

This page documents composite data types used in packets.

## Asseteditor

### AssetEditorAsset

| Field | Type | Nullable |
|-------|------|----------|
| `hash` | `String` | Yes |
| `path` | `AssetPath` | Yes |

### AssetEditorAssetType

| Field | Type | Nullable |
|-------|------|----------|
| `id` | `String` | Yes |
| `icon` | `String` | Yes |
| `isColoredIcon` | `boolean` | No |
| `path` | `String` | Yes |
| `fileExtension` | `String` | Yes |
| `editorType` | `AssetEditorEditorType` | No |

### AssetEditorFileEntry

| Field | Type | Nullable |
|-------|------|----------|
| `path` | `String` | Yes |
| `isDirectory` | `boolean` | No |

### AssetEditorPreviewCameraSettings

| Field | Type | Nullable |
|-------|------|----------|
| `modelScale` | `float` | No |
| `cameraPosition` | `Vector3f` | Yes |
| `cameraOrientation` | `Vector3f` | Yes |

### AssetInfo

| Field | Type | Nullable |
|-------|------|----------|
| `path` | `AssetPath` | Yes |
| `oldPath` | `AssetPath` | Yes |
| `isDeleted` | `boolean` | No |
| `isNew` | `boolean` | No |
| `lastModificationDate` | `long` | No |
| `lastModificationUsername` | `String` | Yes |

### AssetPackManifest

| Field | Type | Nullable |
|-------|------|----------|
| `name` | `String` | Yes |
| `group` | `String` | Yes |
| `website` | `String` | Yes |
| `description` | `String` | Yes |
| `version` | `String` | Yes |
| `authors` | `AuthorInfo[]` | Yes |

### AssetPath

| Field | Type | Nullable |
|-------|------|----------|
| `pack` | `String` | Yes |
| `path` | `String` | Yes |

### AuthorInfo

| Field | Type | Nullable |
|-------|------|----------|
| `name` | `String` | Yes |
| `email` | `String` | Yes |
| `url` | `String` | Yes |

### JsonUpdateCommand

| Field | Type | Nullable |
|-------|------|----------|
| `type` | `JsonUpdateType` | No |
| `path` | `String[]` | Yes |
| `previousValue` | `String` | Yes |
| `firstCreatedProperty` | `String[]` | Yes |
| `rebuildCaches` | `AssetEditorRebuildCaches` | Yes |

### SchemaFile

| Field | Type | Nullable |
|-------|------|----------|
| `content` | `String` | Yes |

### TimestampedAssetReference

| Field | Type | Nullable |
|-------|------|----------|
| `path` | `AssetPath` | Yes |
| `timestamp` | `String` | Yes |

## Buildertools

### BuilderToolArg

| Field | Type | Nullable |
|-------|------|----------|
| `required` | `boolean` | No |
| `argType` | `BuilderToolArgType` | No |
| `boolArg` | `BuilderToolBoolArg` | Yes |
| `floatArg` | `BuilderToolFloatArg` | Yes |
| `intArg` | `BuilderToolIntArg` | Yes |
| `stringArg` | `BuilderToolStringArg` | Yes |
| `blockArg` | `BuilderToolBlockArg` | Yes |
| `maskArg` | `BuilderToolMaskArg` | Yes |
| `brushShapeArg` | `BuilderToolBrushShapeArg` | Yes |
| `brushOriginArg` | `BuilderToolBrushOriginArg` | Yes |
| `brushAxisArg` | `BuilderToolBrushAxisArg` | Yes |
| `rotationArg` | `BuilderToolRotationArg` | Yes |
| `optionArg` | `BuilderToolOptionArg` | Yes |

### BuilderToolBlockArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `String` | Yes |
| `allowPattern` | `boolean` | No |

### BuilderToolBoolArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `boolean` | No |

### BuilderToolBrushAxisArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `BrushAxis` | No |

### BuilderToolBrushData

| Field | Type | Nullable |
|-------|------|----------|
| `width` | `BuilderToolIntArg` | Yes |
| `height` | `BuilderToolIntArg` | Yes |
| `thickness` | `BuilderToolIntArg` | Yes |
| `capped` | `BuilderToolBoolArg` | Yes |
| `shape` | `BuilderToolBrushShapeArg` | Yes |
| `origin` | `BuilderToolBrushOriginArg` | Yes |
| `originRotation` | `BuilderToolBoolArg` | Yes |
| `rotationAxis` | `BuilderToolBrushAxisArg` | Yes |
| `rotationAngle` | `BuilderToolRotationArg` | Yes |
| `mirrorAxis` | `BuilderToolBrushAxisArg` | Yes |
| `material` | `BuilderToolBlockArg` | Yes |
| `favoriteMaterials` | `BuilderToolBlockArg[]` | Yes |
| `mask` | `BuilderToolMaskArg` | Yes |
| `maskAbove` | `BuilderToolMaskArg` | Yes |
| `maskNot` | `BuilderToolMaskArg` | Yes |
| `maskBelow` | `BuilderToolMaskArg` | Yes |
| `maskAdjacent` | `BuilderToolMaskArg` | Yes |
| `maskNeighbor` | `BuilderToolMaskArg` | Yes |
| `maskCommands` | `BuilderToolStringArg[]` | Yes |
| `useMaskCommands` | `BuilderToolBoolArg` | Yes |
| `invertMask` | `BuilderToolBoolArg` | Yes |

### BuilderToolBrushOriginArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `BrushOrigin` | No |

### BuilderToolBrushShapeArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `BrushShape` | No |

### BuilderToolFloatArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `float` | No |
| `min` | `float` | No |
| `max` | `float` | No |

### BuilderToolIntArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `int` | No |
| `min` | `int` | No |
| `max` | `int` | No |

### BuilderToolMaskArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `String` | Yes |

### BuilderToolOptionArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `String` | Yes |
| `options` | `String[]` | Yes |

### BuilderToolRotationArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `Rotation` | No |

### BuilderToolState

| Field | Type | Nullable |
|-------|------|----------|
| `id` | `String` | Yes |
| `isBrush` | `boolean` | No |
| `brushData` | `BuilderToolBrushData` | Yes |
| `args` | `Map<String, BuilderToolArg>` | Yes |

### BuilderToolStringArg

| Field | Type | Nullable |
|-------|------|----------|
| `defaultValue` | `String` | Yes |

## Interaction

### SyncInteractionChain

| Field | Type | Nullable |
|-------|------|----------|
| `activeHotbarSlot` | `int` | No |
| `activeUtilitySlot` | `int` | No |
| `activeToolsSlot` | `int` | No |
| `itemInHandId` | `String` | Yes |
| `utilityItemId` | `String` | Yes |
| `toolsItemId` | `String` | Yes |
| `initial` | `boolean` | No |
| `desync` | `boolean` | No |
| `overrideRootInteraction` | `int` | No |
| `interactionType` | `InteractionType` | No |
| `equipSlot` | `int` | No |
| `chainId` | `int` | No |
| `forkedId` | `ForkedChainId` | Yes |
| `data` | `InteractionChainData` | Yes |
| `state` | `InteractionState` | No |
| `newForks` | `SyncInteractionChain[]` | Yes |
| `operationBaseIndex` | `int` | No |
| `interactionData` | `InteractionSyncData[]` | Yes |

## Interface

### BlockChange

| Field | Type | Nullable |
|-------|------|----------|
| `x` | `int` | No |
| `y` | `int` | No |
| `z` | `int` | No |
| `block` | `int` | No |
| `rotation` | `byte` | No |

### CustomUICommand

| Field | Type | Nullable |
|-------|------|----------|
| `type` | `CustomUICommandType` | No |
| `selector` | `String` | Yes |
| `data` | `String` | Yes |
| `text` | `String` | Yes |

### CustomUIEventBinding

| Field | Type | Nullable |
|-------|------|----------|
| `type` | `CustomUIEventBindingType` | No |
| `selector` | `String` | Yes |
| `data` | `String` | Yes |
| `locksInterface` | `boolean` | No |

### EditorSelection

| Field | Type | Nullable |
|-------|------|----------|
| `minX` | `int` | No |
| `minY` | `int` | No |
| `minZ` | `int` | No |
| `maxX` | `int` | No |
| `maxY` | `int` | No |
| `maxZ` | `int` | No |

### FluidChange

| Field | Type | Nullable |
|-------|------|----------|
| `x` | `int` | No |
| `y` | `int` | No |
| `z` | `int` | No |
| `fluidId` | `int` | No |
| `fluidLevel` | `byte` | No |

### PortalDef

| Field | Type | Nullable |
|-------|------|----------|
| `nameKey` | `String` | Yes |
| `explorationSeconds` | `int` | No |
| `breachSeconds` | `int` | No |

### PortalState

| Field | Type | Nullable |
|-------|------|----------|
| `remainingSeconds` | `int` | No |
| `breaching` | `boolean` | No |

### ServerPlayerListPlayer

| Field | Type | Nullable |
|-------|------|----------|
| `uuid` | `UUID` | No |
| `username` | `String` | Yes |
| `worldUuid` | `UUID` | Yes |
| `ping` | `int` | No |

### ServerPlayerListUpdate

| Field | Type | Nullable |
|-------|------|----------|
| `uuid` | `UUID` | No |
| `worldUuid` | `UUID` | No |

## Window

### CancelCraftingAction

*No fields documented*

### ChangeBlockAction

| Field | Type | Nullable |
|-------|------|----------|
| `down` | `boolean` | No |

### CraftItemAction

*No fields documented*

### CraftRecipeAction

| Field | Type | Nullable |
|-------|------|----------|
| `recipeId` | `String` | Yes |
| `quantity` | `int` | No |

### SelectSlotAction

| Field | Type | Nullable |
|-------|------|----------|
| `slot` | `int` | No |

### SetActiveAction

| Field | Type | Nullable |
|-------|------|----------|
| `state` | `boolean` | No |

### SortItemsAction

| Field | Type | Nullable |
|-------|------|----------|
| `sortType` | `SortType` | No |

### TierUpgradeAction

*No fields documented*

### UpdateCategoryAction

| Field | Type | Nullable |
|-------|------|----------|
| `category` | `String` | No |
| `itemCategory` | `String` | No |

## World

### SetBlockCmd

| Field | Type | Nullable |
|-------|------|----------|
| `index` | `short` | No |
| `blockId` | `int` | No |
| `filler` | `short` | No |
| `rotation` | `byte` | No |

### SetFluidCmd

| Field | Type | Nullable |
|-------|------|----------|
| `index` | `short` | No |
| `fluidId` | `int` | No |
| `fluidLevel` | `byte` | No |

### SleepClock

| Field | Type | Nullable |
|-------|------|----------|
| `startGametime` | `InstantData` | Yes |
| `targetGametime` | `InstantData` | Yes |
| `progress` | `float` | No |
| `durationSeconds` | `float` | No |

### SleepMultiplayer

| Field | Type | Nullable |
|-------|------|----------|
| `sleepersCount` | `int` | No |
| `awakeCount` | `int` | No |
| `awakeSample` | `UUID[]` | Yes |

## Worldmap

### BiomeData

| Field | Type | Nullable |
|-------|------|----------|
| `zoneId` | `int` | No |
| `zoneName` | `String` | Yes |
| `biomeName` | `String` | Yes |
| `biomeColor` | `int` | No |

### ContextMenuItem

| Field | Type | Nullable |
|-------|------|----------|
| `name` | `String` | No |
| `command` | `String` | No |

### MapChunk

| Field | Type | Nullable |
|-------|------|----------|
| `chunkX` | `int` | No |
| `chunkZ` | `int` | No |
| `image` | `MapImage` | Yes |

### MapImage

| Field | Type | Nullable |
|-------|------|----------|
| `width` | `int` | No |
| `height` | `int` | No |
| `data` | `int[]` | Yes |

### MapMarker

| Field | Type | Nullable |
|-------|------|----------|
| `id` | `String` | Yes |
| `name` | `String` | Yes |
| `markerImage` | `String` | Yes |
| `transform` | `Transform` | Yes |
| `contextMenuItems` | `ContextMenuItem[]` | Yes |

---
[Back to Home](Version-2026.01.15-c04fdfe10-Home)