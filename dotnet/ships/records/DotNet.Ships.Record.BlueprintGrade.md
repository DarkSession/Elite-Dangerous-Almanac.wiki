[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BlueprintGrade

# Record: BlueprintGrade

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs:56](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs#L56)

One grade of a blueprint: the modifiers it applies to a module.

## Constructors

### new BlueprintGrade()

> **new BlueprintGrade**(`Features`, `DamageDistribution?`)

#### Parameters

##### Features

`IReadOnlyList<`[`BlueprintFeature`](../wiki/DotNet.Ships.Record.BlueprintFeature)`>`

The stat modifiers this grade applies.

##### DamageDistribution

[`DamageDistribution`](../wiki/DotNet.Ships.Record.DamageDistribution)`?` = `null`

The fixed damage-type split produced at this grade, when the blueprint converts a weapon's damage. Shares are fractions; an absent type deals no damage after conversion.

## Properties

### DamageDistribution

> **DamageDistribution**: [`DamageDistribution`](../wiki/DotNet.Ships.Record.DamageDistribution)`?`

The fixed damage-type split produced at this grade, when the blueprint converts a weapon's damage. Shares are fractions; an absent type deals no damage after conversion.

### Features

> **Features**: `IReadOnlyList<`[`BlueprintFeature`](../wiki/DotNet.Ships.Record.BlueprintFeature)`>`

The stat modifiers this grade applies.
