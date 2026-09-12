[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / PersonalModification

# Record: PersonalModification

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs:27](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs#L27)

One permanent modification a Pioneer Supplies engineer fits.

## Constructors

### new PersonalModification()

> **new PersonalModification**(`Name`, `Target`, `Engineers`, `Modifiers`)

#### Parameters

##### Name

`string`

The display name, such as `Added Melee Damage`.

##### Target

[`PersonalModificationTarget`](../wiki/DotNet.Equipment.Enumeration.PersonalModificationTarget)

What the modification is fitted to.

##### Engineers

`IReadOnlyList<string>`

The engineers who offer it, by their display names.

##### Modifiers

`IReadOnlyList<`[`PersonalModifier`](../wiki/DotNet.Equipment.Record.PersonalModifier)`>`

The stat changes the modification makes. A recipe bought for its unlock alone, such as the weapon scope, states none.

## Properties

### Engineers

> **Engineers**: `IReadOnlyList<string>`

The engineers who offer it, by their display names.

### Modifiers

> **Modifiers**: `IReadOnlyList<`[`PersonalModifier`](../wiki/DotNet.Equipment.Record.PersonalModifier)`>`

The stat changes the modification makes. A recipe bought for its unlock alone, such as the weapon scope, states none.

### Name

> **Name**: `string`

The display name, such as `Added Melee Damage`.

### Target

> **Target**: [`PersonalModificationTarget`](../wiki/DotNet.Equipment.Enumeration.PersonalModificationTarget)

What the modification is fitted to.
