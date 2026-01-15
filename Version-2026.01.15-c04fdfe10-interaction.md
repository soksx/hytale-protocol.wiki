# Interaction Packets

**Version:** 2026.01.15-c04fdfe10

This category contains 5 packet(s).

## Packet Index

| ID | Name | Compressed | Max Size |
|----|------|------------|----------|
| `0x122` | [SyncInteractionChains](#syncinteractionchains) | No | 1.7 GB |
| `0x123` | [CancelInteractionChain](#cancelinteractionchain) | No | 1.0 KB |
| `0x124` | [PlayInteractionFor](#playinteractionfor) | No | 16.4 MB |
| `0x125` | [MountNPC](#mountnpc) | No | 16 bytes |
| `0x126` | [DismountNPC](#dismountnpc) | No | 0 bytes |

---

## SyncInteractionChains

| Property | Value |
|----------|-------|
| Packet ID | `0x122` (290) |
| Compressed | No |
| Fixed Block Size | 0 bytes |
| Variable Field Count | 1 |
| Max Size | 1.7 GB |

### Fields

| Name | Type | Nullable | Max Length |
|------|------|----------|------------|
| `updates` | [SyncInteractionChain](Version-2026.01.15-c04fdfe10-Data-Types#syncinteractionchain)[] | No | 4096000 |

---

## CancelInteractionChain

| Property | Value |
|----------|-------|
| Packet ID | `0x123` (291) |
| Compressed | No |
| Fixed Block Size | 5 bytes |
| Variable Field Count | 1 |
| Max Size | 1.0 KB |
| Nullable Bit Field | 1 byte(s) |

### Fields

| Name | Type | Nullable | Max Length |
|------|------|----------|------------|
| `chainId` | `int` | No | - |
| `forkedId` | `ForkedChainId` | Yes | - |

---

## PlayInteractionFor

| Property | Value |
|----------|-------|
| Packet ID | `0x124` (292) |
| Compressed | No |
| Fixed Block Size | 19 bytes |
| Variable Field Count | 2 |
| Max Size | 16.4 MB |
| Nullable Bit Field | 1 byte(s) |

### Fields

| Name | Type | Nullable | Max Length |
|------|------|----------|------------|
| `entityId` | `int` | No | - |
| `chainId` | `int` | No | - |
| `forkedId` | `ForkedChainId` | Yes | - |
| `operationIndex` | `int` | No | - |
| `interactionId` | `int` | No | - |
| `interactedItemId` | `String` | Yes | 4096000 |
| `interactionType` | `InteractionType` | No | - |
| `cancel` | `boolean` | No | - |

---

## MountNPC

| Property | Value |
|----------|-------|
| Packet ID | `0x125` (293) |
| Compressed | No |
| Fixed Block Size | 16 bytes |
| Variable Field Count | 0 |
| Max Size | 16 bytes |

### Fields

| Name | Type | Nullable | Max Length |
|------|------|----------|------------|
| `anchorX` | `float` | No | - |
| `anchorY` | `float` | No | - |
| `anchorZ` | `float` | No | - |
| `entityId` | `int` | No | - |

---

## DismountNPC

| Property | Value |
|----------|-------|
| Packet ID | `0x126` (294) |
| Compressed | No |
| Fixed Block Size | 0 bytes |
| Variable Field Count | 0 |
| Max Size | 0 bytes |

---
[Back to Home](Version-2026.01.15-c04fdfe10-Home)