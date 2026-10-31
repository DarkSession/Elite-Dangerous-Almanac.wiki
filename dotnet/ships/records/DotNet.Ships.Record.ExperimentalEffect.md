[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ExperimentalEffect

# Record: ExperimentalEffect

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs#L79)

One experimental effect: the stat modifiers and the behaviour it applies. An experimental effect is applied in one step, unlike a blueprint whose grades are rolled up to.

## Constructors

### new ExperimentalEffect()

> **new ExperimentalEffect**(`Name`, `Modifiers`, `DamageDistribution?`, `Description?`)

#### Parameters

##### Name

`string`

The in-game display name, such as `Mass Manager`.

##### Modifiers

`IReadOnlyList<`[`ExperimentalContribution`](../wiki/DotNet.Ships.Record.ExperimentalContribution)`>`

The stat contributions this effect applies. The list is empty for a purely qualitative effect, whose behaviour is a gameplay flag with no numeric magnitude the data exposes. Such an effect still carries a `Description`. A damage-type conversion is carried by `DamageDistribution` instead, because a split is a nested record rather than a scalar contribution.

##### DamageDistribution

[`DamageDistribution`](../wiki/DotNet.Ships.Record.DamageDistribution)`?` = `null`

The fixed damage-type split the effect produces, when it converts a weapon's damage.

##### Description

`string?` = `null`

A short note on what the effect does in game, present on the effects whose behaviour the modifiers do not fully carry.

## Properties

### DamageDistribution

> **DamageDistribution**: [`DamageDistribution`](../wiki/DotNet.Ships.Record.DamageDistribution)`?`

The fixed damage-type split the effect produces, when it converts a weapon's damage.

### Description

> **Description**: `string?`

A short note on what the effect does in game, present on the effects whose behaviour the modifiers do not fully carry.

### Modifiers

> **Modifiers**: `IReadOnlyList<`[`ExperimentalContribution`](../wiki/DotNet.Ships.Record.ExperimentalContribution)`>`

The stat contributions this effect applies. The list is empty for a purely qualitative effect, whose behaviour is a gameplay flag with no numeric magnitude the data exposes. Such an effect still carries a `Description`. A damage-type conversion is carried by `DamageDistribution` instead, because a split is a nested record rather than a scalar contribution.

### Name

> **Name**: `string`

The in-game display name, such as `Mass Manager`.
