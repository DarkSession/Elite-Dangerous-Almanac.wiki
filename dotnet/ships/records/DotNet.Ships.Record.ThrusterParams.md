[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ThrusterParams

# Record: ThrusterParams

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L37)

A fitted thruster's post-engineering mass curves.

## Remarks

Enhanced performance thrusters answer speed and handling on two different curves. A thruster that carries neither [`SpeedCurve`](../wiki/DotNet.Ships.Record.ThrusterParams#speedcurve) nor [`RotationCurve`](../wiki/DotNet.Ships.Record.ThrusterParams#rotationcurve) uses its own values for both.

## Constructors

### new ThrusterParams()

> **new ThrusterParams**(`MinMass`, `OptMass`, `MaxMass`, `MinMultiplier`, `OptMultiplier`, `MaxMultiplier`)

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

### RotationCurve

> **RotationCurve**: [`ThrusterCurveParams`](../wiki/DotNet.Ships.Record.ThrusterCurveParams)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:50](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L50)

The pitch, roll and yaw curve, where it differs from the speed curve.

### SpeedCurve

> **SpeedCurve**: [`ThrusterCurveParams`](../wiki/DotNet.Ships.Record.ThrusterCurveParams)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L47)

The speed and boost curve, where it differs from the handling curve.
