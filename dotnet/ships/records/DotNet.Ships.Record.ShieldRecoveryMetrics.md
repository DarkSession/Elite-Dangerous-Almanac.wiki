[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ShieldRecoveryMetrics

# Record: ShieldRecoveryMetrics

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs:36](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs#L36)

The time and the rates for a shield to return after collapsing.

## Constructors

### new ShieldRecoveryMetrics()

> **new ShieldRecoveryMetrics**(`RegenRate`, `BrokenRegenRate`, `RecoveryTime`, `RegenTime`)

#### Parameters

##### RegenRate

`double`

The megajoules per second regenerated while the shield is raised.

##### BrokenRegenRate

`double`

The megajoules per second regenerated while the shield is broken.

##### RecoveryTime

`double`

The seconds from collapse to the half-strength threshold where the shield rises, the sixteen second delay included.

##### RegenTime

`double`

The seconds from the half-strength threshold to full strength.

## Properties

### BrokenRegenRate

> **BrokenRegenRate**: `double`

The megajoules per second regenerated while the shield is broken.

### RecoveryTime

> **RecoveryTime**: `double`

The seconds from collapse to the half-strength threshold where the shield rises, the sixteen second delay included.

### RegenRate

> **RegenRate**: `double`

The megajoules per second regenerated while the shield is raised.

### RegenTime

> **RegenTime**: `double`

The seconds from the half-strength threshold to full strength.
