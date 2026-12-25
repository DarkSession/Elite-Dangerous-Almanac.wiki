[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / OptionalSlotSpec

# Record: OptionalSlotSpec

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs:144](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs#L144)

One optional-internal mount in a hull's layout.

## Constructors

### new OptionalSlotSpec()

> **new OptionalSlotSpec**(`Size`, `Restriction?`, `Name?`, `AlsoTakes?`)

#### Parameters

##### Size

`int`

Mount class, 1 to 8.

##### Restriction

[`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?` = `null`

A restriction, when the mount only takes one family of modules.

##### Name

`string?` = `null`

The mount's own journal slot key, when the numbering rules do not reproduce it — the Anaconda's `Slot14_Size1`, the Type-9 Heavy's `Slot00_Size8`. The `_SizeN` in such a key may disagree with `Size`, which is always the mount's real class: the Keelback's `Slot03_Size3` names a size-4 mount. That is Frontier's own text, kept as it is.

##### AlsoTakes

[`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?` = `null`

A restriction whose reserved modules this unrestricted mount takes in addition to every ordinary optional module. A module whose [`OutfittingModule.RestrictedToSlot`](../wiki/DotNet.Ships.Record.OutfittingModule#restrictedtoslot-1) is [`SlotRestriction.Cargo`](../wiki/DotNet.Ships.Enumeration.SlotRestriction#cargo) fits a mount with that value. Only the Copperhead has any: its `Slot02_Size6` and `Slot03_Size5` take the Mk II Cargo Racks, and its other optional mounts do not.

## Properties

### AlsoTakes

> **AlsoTakes**: [`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?`

A restriction whose reserved modules this unrestricted mount takes in addition to every ordinary optional module. A module whose [`OutfittingModule.RestrictedToSlot`](../wiki/DotNet.Ships.Record.OutfittingModule#restrictedtoslot-1) is [`SlotRestriction.Cargo`](../wiki/DotNet.Ships.Enumeration.SlotRestriction#cargo) fits a mount with that value. Only the Copperhead has any: its `Slot02_Size6` and `Slot03_Size5` take the Mk II Cargo Racks, and its other optional mounts do not.

### Name

> **Name**: `string?`

The mount's own journal slot key, when the numbering rules do not reproduce it — the Anaconda's `Slot14_Size1`, the Type-9 Heavy's `Slot00_Size8`. The `_SizeN` in such a key may disagree with `Size`, which is always the mount's real class: the Keelback's `Slot03_Size3` names a size-4 mount. That is Frontier's own text, kept as it is.

### Restriction

> **Restriction**: [`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?`

A restriction, when the mount only takes one family of modules.

### Size

> **Size**: `int`

Mount class, 1 to 8.
