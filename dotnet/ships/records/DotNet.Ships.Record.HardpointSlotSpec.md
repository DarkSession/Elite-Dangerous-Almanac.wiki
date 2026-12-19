[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / HardpointSlotSpec

# Record: HardpointSlotSpec

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs:120](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs#L120)

One weapon hardpoint in a hull's layout.

## Constructors

### new HardpointSlotSpec()

> **new HardpointSlotSpec**(`Size`, `Restriction?`, `Name?`, `AlsoTakes?`)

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

##### AlsoTakes

[`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?` = `null`

A restriction whose reserved modules this unrestricted mount takes in addition to every weapon. A module whose [`OutfittingModule.RestrictedToSlot`](../wiki/DotNet.Ships.Record.OutfittingModule#restrictedtoslot-1) is [`SlotRestriction.Mining`](../wiki/DotNet.Ships.Enumeration.SlotRestriction#mining) fits a mount with that value. Only the Anaconda Mk II has any: its `LargeHardpoint3` and `LargeHardpoint4` take the Mining Volley Repeater, and its other hardpoints do not.

## Properties

### AlsoTakes

> **AlsoTakes**: [`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?`

A restriction whose reserved modules this unrestricted mount takes in addition to every weapon. A module whose [`OutfittingModule.RestrictedToSlot`](../wiki/DotNet.Ships.Record.OutfittingModule#restrictedtoslot-1) is [`SlotRestriction.Mining`](../wiki/DotNet.Ships.Enumeration.SlotRestriction#mining) fits a mount with that value. Only the Anaconda Mk II has any: its `LargeHardpoint3` and `LargeHardpoint4` take the Mining Volley Repeater, and its other hardpoints do not.

### Name

> **Name**: `string?`

The mount's own journal slot key, when the numbering rules do not reproduce it — the Type-8 Transporter's `SmallHardpoint4`, the Caspian Explorer's out-of-order mediums. Absent when the rules are right.

### Restriction

> **Restriction**: [`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?`

A restriction, when the mount only takes one family of weapons. Only the Type-11 Prospector has any.

### Size

> **Size**: `int`

Mount class, 1 for small through 4 for huge.
