[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / SuitLoadout

# Record: SuitLoadout

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/SuitLoadout.cs:128](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Equipment/SuitLoadout.cs#L128)

A suit loadout read from a journal event.

## Constructors

### new SuitLoadout()

> **new SuitLoadout**(`Suit`, `Grade`, `Stats`, `Modifications`, `Modifiers`, `Weapons`, `ImportOutcomes`, `SuitId?`, `LoadoutId?`, `Name?`)

#### Parameters

##### Suit

[`Suit`](../wiki/DotNet.Equipment.Record.Suit)

The suit the event names.

##### Grade

`int`

The grade the suit is owned at.

##### Stats

[`SuitGrade`](../wiki/DotNet.Equipment.Record.SuitGrade)

The suit's stats at that grade.

##### Modifications

`IReadOnlyList<`[`FittedPersonalModification`](../wiki/DotNet.Equipment.Record.FittedPersonalModification)`>`

The modifications the suit carries.

##### Modifiers

`IReadOnlyList<`[`PersonalModifier`](../wiki/DotNet.Equipment.Record.PersonalModifier)`>`

The stat changes those modifications make.

##### Weapons

`IReadOnlyList<`[`FittedPersonalWeapon`](../wiki/DotNet.Equipment.Record.FittedPersonalWeapon)`>`

The weapons the loadout fits, in the event's own order.

##### ImportOutcomes

`IReadOnlyList<`[`SuitLoadoutImportOutcome`](../wiki/DotNet.Equipment.Record.SuitLoadoutImportOutcome)`>`

Everything the read passed over, in the order it was met.

##### SuitId

`long?` = `null`

The game's own identifier for the owned suit.

##### LoadoutId

`long?` = `null`

The game's own identifier for the saved loadout.

##### Name

`string?` = `null`

The name the player gave the loadout.

## Properties

### Grade

> **Grade**: `int`

The grade the suit is owned at.

### ImportOutcomes

> **ImportOutcomes**: `IReadOnlyList<`[`SuitLoadoutImportOutcome`](../wiki/DotNet.Equipment.Record.SuitLoadoutImportOutcome)`>`

Everything the read passed over, in the order it was met.

### LoadoutId

> **LoadoutId**: `long?`

The game's own identifier for the saved loadout.

### Modifications

> **Modifications**: `IReadOnlyList<`[`FittedPersonalModification`](../wiki/DotNet.Equipment.Record.FittedPersonalModification)`>`

The modifications the suit carries.

### Modifiers

> **Modifiers**: `IReadOnlyList<`[`PersonalModifier`](../wiki/DotNet.Equipment.Record.PersonalModifier)`>`

The stat changes those modifications make.

### Name

> **Name**: `string?`

The name the player gave the loadout.

### Stats

> **Stats**: [`SuitGrade`](../wiki/DotNet.Equipment.Record.SuitGrade)

The suit's stats at that grade.

### Suit

> **Suit**: [`Suit`](../wiki/DotNet.Equipment.Record.Suit)

The suit the event names.

### SuitId

> **SuitId**: `long?`

The game's own identifier for the owned suit.

### Weapons

> **Weapons**: `IReadOnlyList<`[`FittedPersonalWeapon`](../wiki/DotNet.Equipment.Record.FittedPersonalWeapon)`>`

The weapons the loadout fits, in the event's own order.

## Methods

### Parse()

> `static` **Parse**(`loadout`): [`SuitLoadout`](../wiki/DotNet.Equipment.Record.SuitLoadout)

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/SuitLoadout.cs:156](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Equipment/SuitLoadout.cs#L156)

Reads a suit loadout event.

#### Parameters

##### loadout

[`SuitLoadoutEvent`](../wiki/DotNet.Equipment.Record.SuitLoadoutEvent)

The event, as the journal states it.

#### Returns

[`SuitLoadout`](../wiki/DotNet.Equipment.Record.SuitLoadout)

The loadout, with every weapon fitted and every stat change applied.

#### Remarks

A read never refuses an entry it can pass over: an unknown weapon, an unknown mount, a grade outside the ladder and an unknown modification are all reported in [`ImportOutcomes`](../wiki/DotNet.Equipment.Record.SuitLoadout#importoutcomes-1) and the rest of the loadout is read. What it refuses is an event it cannot identify a suit from, and one that fits two weapons to one mount.

#### Exceptions

`ArgumentNullException`

The event, or a field it must carry, is absent.

`FormatException`

No catalogue carries the stated suit, or one mount is named twice.
