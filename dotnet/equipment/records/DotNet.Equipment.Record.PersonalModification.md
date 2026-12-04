[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / PersonalModification

# Record: PersonalModification

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs#L27)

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
