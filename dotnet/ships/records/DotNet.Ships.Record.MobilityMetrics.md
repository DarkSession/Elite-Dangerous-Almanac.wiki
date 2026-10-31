[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / MobilityMetrics

# Record: MobilityMetrics

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:100](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L100)

Speed and rotation rates for one loaded ship, at full ENG.

## Remarks

The loaded mass is reported so a caller that never states the mass itself can read what the curve was evaluated at. Against the fitted curve's optimal and maximum masses it is the build's position on that curve.

## Constructors

### new MobilityMetrics()

> **new MobilityMetrics**(`LoadedMass`, `Speed`, `Boost`, `Pitch`, `Roll`, `Yaw`, `MassCurveMultiplier`, `RotationMassCurveMultiplier`)

#### Parameters

##### LoadedMass

`double`

The loaded mass the figures were calculated at, in tonnes.

##### Speed

`double`

The top speed at this mass and four ENG pips, in metres per second.

##### Boost

`double`

The boost speed at this mass, in metres per second.

##### Pitch

`double`

The pitch rate at this mass and four ENG pips, in degrees per second.

##### Roll

`double`

The roll rate at this mass and four ENG pips, in degrees per second.

##### Yaw

`double`

The yaw rate at this mass and four ENG pips, in degrees per second.

##### MassCurveMultiplier

`double`

The speed curve's multiplier at this loaded mass.

##### RotationMassCurveMultiplier

`double`

The rotation curve's multiplier, which differs for enhanced performance thrusters.

## Properties

### Boost

> **Boost**: `double`

The boost speed at this mass, in metres per second.

### LoadedMass

> **LoadedMass**: `double`

The loaded mass the figures were calculated at, in tonnes.

### MassCurveMultiplier

> **MassCurveMultiplier**: `double`

The speed curve's multiplier at this loaded mass.

### Pitch

> **Pitch**: `double`

The pitch rate at this mass and four ENG pips, in degrees per second.

### Roll

> **Roll**: `double`

The roll rate at this mass and four ENG pips, in degrees per second.

### RotationMassCurveMultiplier

> **RotationMassCurveMultiplier**: `double`

The rotation curve's multiplier, which differs for enhanced performance thrusters.

### Speed

> **Speed**: `double`

The top speed at this mass and four ENG pips, in metres per second.

### Yaw

> **Yaw**: `double`

The yaw rate at this mass and four ENG pips, in degrees per second.
