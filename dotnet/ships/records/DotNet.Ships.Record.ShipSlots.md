[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ShipSlots

# Record: ShipSlots

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs:131](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs#L131)

A hull's full slot layout.

## Remarks

The armour mount is not listed, because it is not sized: a hull's armour options are ordinary modules tied to the hull by their own ship field.

## Constructors

### new ShipSlots()

> **new ShipSlots**(`Symbol`, `Core`, `Hardpoints`, `Utility`, `Optional`)

#### Parameters

##### Symbol

`string`

Hull symbol, matching the ship catalogue.

##### Core

[`CoreSlots`](../wiki/DotNet.Ships.Record.CoreSlots)

The seven core-internal sizes.

##### Hardpoints

`IReadOnlyList<`[`HardpointSlotSpec`](../wiki/DotNet.Ships.Record.HardpointSlotSpec)`>`

Weapon hardpoints, largest first.

##### Utility

`int`

Number of tiny utility mounts.

##### Optional

`IReadOnlyList<`[`OptionalSlotSpec`](../wiki/DotNet.Ships.Record.OptionalSlotSpec)`>`

Optional-internal mounts, largest first.

## Properties

### Core

> **Core**: [`CoreSlots`](../wiki/DotNet.Ships.Record.CoreSlots)

The seven core-internal sizes.

### Hardpoints

> **Hardpoints**: `IReadOnlyList<`[`HardpointSlotSpec`](../wiki/DotNet.Ships.Record.HardpointSlotSpec)`>`

Weapon hardpoints, largest first.

### Optional

> **Optional**: `IReadOnlyList<`[`OptionalSlotSpec`](../wiki/DotNet.Ships.Record.OptionalSlotSpec)`>`

Optional-internal mounts, largest first.

### Symbol

> **Symbol**: `string`

Hull symbol, matching the ship catalogue.

### Utility

> **Utility**: `int`

Number of tiny utility mounts.
