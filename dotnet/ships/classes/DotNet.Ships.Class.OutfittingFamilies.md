[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / OutfittingFamilies

# Class: OutfittingFamilies

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilies.cs:13](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilies.cs#L13)

The canonical English display name of every outfitting module family.

## Remarks

The names are Frontier's own outfitting category labels where the game publishes one, and this library's descriptive name for the families it does not. They are canonical English, not localized interface text; the i18n area answers for a locale.

## Properties

### All

> `static` **All**: `IReadOnlyDictionary<`[`OutfittingFamilyId`](../wiki/DotNet.Ships.Enumeration.OutfittingFamilyId)`, string>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilies.cs:18](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilies.cs#L18)

Every family's canonical English display name, keyed by id.

## Methods

### DisplayName()

> `static` **DisplayName**(`family`): `string`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilies.cs:24](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/dotnet/src/EliteDangerousAlmanac/Ships/OutfittingFamilies.cs#L24)

The canonical English display name of one family.

#### Parameters

##### family

`this` [`OutfittingFamilyId`](../wiki/DotNet.Ships.Enumeration.OutfittingFamilyId)

The family to name.

#### Returns

`string`

The display name.

#### Exceptions

`ArgumentOutOfRangeException`

`family` is not a member.
