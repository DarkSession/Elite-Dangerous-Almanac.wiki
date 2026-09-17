[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / HardpointSlotSpec

# Record: HardpointSlotSpec

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs:107](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs#L107)

One weapon hardpoint in a hull's layout.

## Constructors

### new HardpointSlotSpec()

> **new HardpointSlotSpec**(`Size`, `Restriction?`, `Name?`)

#### Parameters

##### Size

`int`

Mount class, 1 for small through 4 for huge.

##### Restriction

[`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?` = `null`

A restriction, when the mount only takes one family of weapons. Only the Type-11 Prospector has any.

##### Name

`string?` = `null`

The mount's own journal slot key, when the numbering rules do not reproduce it — the Type-8 Transporter's `SmallHardpoint4`, the Caspian Explorer's out-of-order mediums. Absent when the rules are right.

## Properties

### Name

> **Name**: `string?`

The mount's own journal slot key, when the numbering rules do not reproduce it — the Type-8 Transporter's `SmallHardpoint4`, the Caspian Explorer's out-of-order mediums. Absent when the rules are right.

### Restriction

> **Restriction**: [`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?`

A restriction, when the mount only takes one family of weapons. Only the Type-11 Prospector has any.

### Size

> **Size**: `int`

Mount class, 1 for small through 4 for huge.
