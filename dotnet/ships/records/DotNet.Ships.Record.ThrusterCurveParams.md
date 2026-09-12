[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ThrusterCurveParams

# Record: ThrusterCurveParams

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:17](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L17)

One post-engineering thruster performance curve.

## Remarks

Every value must be finite and zero or more, and the masses and the multipliers must follow the order [`IMassCurve`](../wiki/DotNet.Ships.Interface.IMassCurve) documents.

## Constructors

### new ThrusterCurveParams()

> **new ThrusterCurveParams**(`MinMass`, `OptMass`, `MaxMass`, `MinMultiplier`, `OptMultiplier`, `MaxMultiplier`)

#### Parameters

##### MinMass

`double`

The loaded mass at which performance reaches the maximum multiplier, in tonnes.

##### OptMass

`double`

The loaded mass at which performance is exactly the optimal multiplier, in tonnes.

##### MaxMass

`double`

The largest loaded mass the thrusters can move, in tonnes.

##### MinMultiplier

`double`

The performance multiplier at the maximum mass.

##### OptMultiplier

`double`

The performance multiplier at the optimal mass.

##### MaxMultiplier

`double`

The performance multiplier at the minimum mass.

## Properties

### MaxMass

> **MaxMass**: `double`

The largest loaded mass the thrusters can move, in tonnes.

### MaxMultiplier

> **MaxMultiplier**: `double`

The performance multiplier at the minimum mass.

### MinMass

> **MinMass**: `double`

The loaded mass at which performance reaches the maximum multiplier, in tonnes.

### MinMultiplier

> **MinMultiplier**: `double`

The performance multiplier at the maximum mass.

### OptMass

> **OptMass**: `double`

The loaded mass at which performance is exactly the optimal multiplier, in tonnes.

### OptMultiplier

> **OptMultiplier**: `double`

The performance multiplier at the optimal mass.
