[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ShieldBoosterParams

# Record: ShieldBoosterParams

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs#L73)

One fitted, powered shield booster's contribution.

## Constructors

### new ShieldBoosterParams()

> **new ShieldBoosterParams**(`ShieldBoost?`)

#### Parameters

##### ShieldBoost

`double` = `0`

The strength bonus, as a fraction. A fifth is a twenty percent boost.

## Properties

### Resistances

> **Resistances**: [`DamageTypeValues`](../wiki/DotNet.Ships.Record.DamageTypeValues)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs:76](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs#L76)

The booster's own resistances, each a fraction.

### ShieldBoost

> **ShieldBoost**: `double`

The strength bonus, as a fraction. A fifth is a twenty percent boost.

## Methods

### FromStats()

> `static` **FromStats**(`stats`): [`ShieldBoosterParams`](../wiki/DotNet.Ships.Record.ShieldBoosterParams)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs#L82)

Reads a booster's bonus and resistances off a module's stats.

#### Parameters

##### stats

[`ModuleStats`](../wiki/DotNet.Ships.Class.ModuleStats)

The module's stats, post-engineering.

#### Returns

[`ShieldBoosterParams`](../wiki/DotNet.Ships.Record.ShieldBoosterParams)

The booster constants the stats carry.

#### Exceptions

`ArgumentNullException`

`stats` is `null`.
