[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / FixedMountRepair

# Record: FixedMountRepair

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:108](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L108)

The outcome of repairing one mount an operational build keeps filled.

## Constructors

### new FixedMountRepair()

> **new FixedMountRepair**(`Status`, `Slot`, `Symbol?`)

#### Parameters

##### Status

[`FixedMountRepairStatus`](../wiki/DotNet.Ships.Enumeration.FixedMountRepairStatus)

What the repair did.

##### Slot

`string`

The mount key in the build's own spelling, or the request where the build holds no such mount.

##### Symbol

`string?` = `null`

The article the mount holds afterwards. It is absent where the hull states no stock article, and where the named mount is not one an operational build keeps filled.

## Properties

### Slot

> **Slot**: `string`

The mount key in the build's own spelling, or the request where the build holds no such mount.

### Status

> **Status**: [`FixedMountRepairStatus`](../wiki/DotNet.Ships.Enumeration.FixedMountRepairStatus)

What the repair did.

### Symbol

> **Symbol**: `string?`

The article the mount holds afterwards. It is absent where the hull states no stock article, and where the named mount is not one an operational build keeps filled.
