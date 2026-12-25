[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BuildSlot

# Record: BuildSlot

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs#L34)

One mount on a hull — its stable key, its kind and its size.

## Remarks

[`Kind`](../wiki/DotNet.Ships.Record.BuildSlot#kind-1) decides which of the optional fields carries a value. A core mount names its [`Core`](../wiki/DotNet.Ships.Record.BuildSlot#core-1) function and carries no restriction; a hardpoint or an optional internal may carry a [`Restriction`](../wiki/DotNet.Ships.Record.BuildSlot#restriction-1) and never names a core function; only a hardpoint or an optional internal may carry [`AlsoTakes`](../wiki/DotNet.Ships.Record.BuildSlot#alsotakes-1); a utility, armour or cargo-hatch mount carries none of them.

## Constructors

### new BuildSlot()

> **new BuildSlot**(`Key`, `Kind`, `Size`, `Core?`, `Restriction?`, `AlsoTakes?`)

#### Parameters

##### Key

`string`

The stable, journal-compatible slot key, such as `PowerPlant`, `HugeHardpoint1`, `Slot01_Size6` or `Military01`. Every slot-key argument takes this string, matched without regard to case and otherwise exactly. Enumerate the keys rather than typing them: the numbering looks regular and on some hulls is not.

##### Kind

[`SlotKind`](../wiki/DotNet.Ships.Enumeration.SlotKind)

Which kind of mount this is.

##### Size

`int`

The mount's class. Core, optional and hardpoint mounts are 1 to 8; a utility mount and the armour mount use 0, because their fit rules are not size-based; the cargo hatch uses 1.

##### Core

[`CoreSlotType`](../wiki/DotNet.Ships.Enumeration.CoreSlotType)`?` = `null`

The core function this mount accepts, on a core mount only.

##### Restriction

[`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?` = `null`

The module family this mount requires, when it is restricted.

##### AlsoTakes

[`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?` = `null`

A restriction whose reserved modules this unrestricted mount takes in addition to every module of its own kind, on a hardpoint or an optional internal only. See [`HardpointSlotSpec.AlsoTakes`](../wiki/DotNet.Ships.Record.HardpointSlotSpec#alsotakes-1) and [`OptionalSlotSpec.AlsoTakes`](../wiki/DotNet.Ships.Record.OptionalSlotSpec#alsotakes-1).

## Properties

### AlsoTakes

> **AlsoTakes**: [`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?`

A restriction whose reserved modules this unrestricted mount takes in addition to every module of its own kind, on a hardpoint or an optional internal only. See [`HardpointSlotSpec.AlsoTakes`](../wiki/DotNet.Ships.Record.HardpointSlotSpec#alsotakes-1) and [`OptionalSlotSpec.AlsoTakes`](../wiki/DotNet.Ships.Record.OptionalSlotSpec#alsotakes-1).

### Core

> **Core**: [`CoreSlotType`](../wiki/DotNet.Ships.Enumeration.CoreSlotType)`?`

The core function this mount accepts, on a core mount only.

### Key

> **Key**: `string`

The stable, journal-compatible slot key, such as `PowerPlant`, `HugeHardpoint1`, `Slot01_Size6` or `Military01`. Every slot-key argument takes this string, matched without regard to case and otherwise exactly. Enumerate the keys rather than typing them: the numbering looks regular and on some hulls is not.

### Kind

> **Kind**: [`SlotKind`](../wiki/DotNet.Ships.Enumeration.SlotKind)

Which kind of mount this is.

### Restriction

> **Restriction**: [`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?`

The module family this mount requires, when it is restricted.

### Size

> **Size**: `int`

The mount's class. Core, optional and hardpoint mounts are 1 to 8; a utility mount and the armour mount use 0, because their fit rules are not size-based; the cargo hatch uses 1.
