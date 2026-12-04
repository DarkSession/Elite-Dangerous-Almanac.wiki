[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BlueprintFeature

# Record: BlueprintFeature

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs#L33)

One stat a blueprint grade modifies, bounded by the quality roll.

## Constructors

### new BlueprintFeature()

> **new BlueprintFeature**(`Label`, `Method`, `Min`, `Max`)

#### Parameters

##### Label

`string`

The journal modifier label the stat is known by, such as `FSDOptimalMass`. These are the journal's own labels, with one deliberate exception: the recipes that shorten a weapon's fire interval carry `BurstInterval`, the stat they change, where a journal reports the resulting rate of fire instead. `GuardianModuleResistance` is the other non-scalar case: it grants a capability, and its stated bounds are not arithmetic.

##### Method

[`ModifierMethod`](../wiki/DotNet.Ships.Enumeration.ModifierMethod)

How the value applies.

##### Min

`double`

The modifier value at quality zero, the worst roll.

##### Max

`double`

The modifier value at quality one, the best roll.

## Properties

### Label

> **Label**: `string`

The journal modifier label the stat is known by, such as `FSDOptimalMass`. These are the journal's own labels, with one deliberate exception: the recipes that shorten a weapon's fire interval carry `BurstInterval`, the stat they change, where a journal reports the resulting rate of fire instead. `GuardianModuleResistance` is the other non-scalar case: it grants a capability, and its stated bounds are not arithmetic.

### Max

> **Max**: `double`

The modifier value at quality one, the best roll.

### Method

> **Method**: [`ModifierMethod`](../wiki/DotNet.Ships.Enumeration.ModifierMethod)

How the value applies.

### Min

> **Min**: `double`

The modifier value at quality zero, the worst roll.
