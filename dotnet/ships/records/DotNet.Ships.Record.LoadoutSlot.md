[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutSlot

# Record: LoadoutSlot

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs#L34)

A point-in-time view of one hull mount.

## Remarks

The view is detached from the build it came from, so read it again after an edit that changes the build. Every edit and every candidate query lives on the build itself and takes the mount's [`BuildSlot.Key`](../wiki/DotNet.Ships.Record.BuildSlot#key-1), which is what keeps this value free of lifecycle rules.

## Constructors

### new LoadoutSlot()

> **new LoadoutSlot**(`Slot`, `Name`, `Module`, `Removable`, `ImmovableReason?`)

#### Parameters

##### Slot

[`BuildSlot`](../wiki/DotNet.Ships.Record.BuildSlot)

The mount itself: its key, its kind and its size.

##### Name

`string`

The English label, such as `Frame Shift Drive`.

##### Module

[`FittedModule`](../wiki/DotNet.Ships.Record.FittedModule)`?`

The fitted module, or `null` when the mount is empty.

##### Removable

`bool`

Whether an edit may empty this mount.

##### ImmovableReason

[`ImmovableReason`](../wiki/DotNet.Ships.Enumeration.ImmovableReason)`?` = `null`

Why the mount cannot be emptied, and `null` when `Removable` is set.

## Properties

### ImmovableReason

> **ImmovableReason**: [`ImmovableReason`](../wiki/DotNet.Ships.Enumeration.ImmovableReason)`?`

Why the mount cannot be emptied, and `null` when `Removable` is set.

### Key

> **Key**: `string`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs#L42)

The mount's stable journal key, which every edit takes.

### Kind

> **Kind**: [`SlotKind`](../wiki/DotNet.Ships.Enumeration.SlotKind)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs:45](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs#L45)

Which kind of mount this is.

### Module

> **Module**: [`FittedModule`](../wiki/DotNet.Ships.Record.FittedModule)`?`

The fitted module, or `null` when the mount is empty.

### Name

> **Name**: `string`

The English label, such as `Frame Shift Drive`.

### Removable

> **Removable**: `bool`

Whether an edit may empty this mount.

### Size

> **Size**: `int`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs#L48)

The mount's class.

### Slot

> **Slot**: [`BuildSlot`](../wiki/DotNet.Ships.Record.BuildSlot)

The mount itself: its key, its kind and its size.
