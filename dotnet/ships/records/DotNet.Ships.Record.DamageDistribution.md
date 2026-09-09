[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / DamageDistribution

# Record: DamageDistribution

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:187](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L187)

How a weapon's damage splits across the damage types, as fractions of one shot.

## Remarks

The conventional shares — kinetic, thermal, explosive, absolute and any unclassified share — partition the damage and sum to 1; a type a weapon does not deal is absent rather than zero. Kinetic, thermal and explosive damage meet the defender's resistance of the same name. No shield or hull resistance reduces absolute damage, and in-game verification does not establish the type or the mitigation of unclassified damage.

The anti-xeno share is different: it overlays the conventional split instead of partitioning it, flagging the portion that is effective against Thargoid targets. It is expressed relative to conventional damage and can exceed 1, so the values can sum past 1.

## Constructors

### new DamageDistribution()

> **new DamageDistribution**(`Kinetic?`, `Thermal?`, `Explosive?`, `Absolute?`, `Unclassified?`, `AntiXeno?`)

#### Parameters

##### Kinetic

`double?` = `null`

Kinetic share of one shot's damage.

##### Thermal

`double?` = `null`

Thermal share of one shot's damage.

##### Explosive

`double?` = `null`

Explosive share of one shot's damage.

##### Absolute

`double?` = `null`

Absolute share — damage no resistance reduces.

##### Unclassified

`double?` = `null`

Share that in-game verification does not classify.

##### AntiXeno

`double?` = `null`

Anti-xeno ratio: the amount effective against Thargoids divided by conventional damage.

## Properties

### Absolute

> **Absolute**: `double?`

Absolute share — damage no resistance reduces.

### AntiXeno

> **AntiXeno**: `double?`

Anti-xeno ratio: the amount effective against Thargoids divided by conventional damage.

### Explosive

> **Explosive**: `double?`

Explosive share of one shot's damage.

### Kinetic

> **Kinetic**: `double?`

Kinetic share of one shot's damage.

### Thermal

> **Thermal**: `double?`

Thermal share of one shot's damage.

### Unclassified

> **Unclassified**: `double?`

Share that in-game verification does not classify.
