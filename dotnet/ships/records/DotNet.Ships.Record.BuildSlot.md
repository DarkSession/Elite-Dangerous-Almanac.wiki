[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BuildSlot

# Record: BuildSlot

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs:28](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/dotnet/src/EliteDangerousAlmanac/Ships/BuildSlot.cs#L28)

One mount on a hull — its stable key, its kind and its size.

## Remarks

[`Kind`](../wiki/DotNet.Ships.Record.BuildSlot#kind-1) decides which of the two optional fields carries a value. A core mount names its [`Core`](../wiki/DotNet.Ships.Record.BuildSlot#core-1) function and carries no restriction; a hardpoint or an optional internal may carry a [`Restriction`](../wiki/DotNet.Ships.Record.BuildSlot#restriction-1) and never names a core function; a utility, armour or cargo-hatch mount carries neither.

## Constructors

### new BuildSlot()

> **new BuildSlot**(`Key`, `Kind`, `Size`, `Core?`, `Restriction?`)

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

## Properties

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
