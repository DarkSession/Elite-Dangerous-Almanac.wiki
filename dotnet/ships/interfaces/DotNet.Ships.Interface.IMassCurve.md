[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / IMassCurve

# Interface: IMassCurve

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs:18](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs#L18)

The three masses and three multipliers one power-law mass curve passes through.

## Remarks

A thruster's performance multiplier and a shield generator's strength multiplier are read off the same curve. Normalise the mass into the range from zero through one, between the maximum and the minimum mass. Raise it to the exponent that makes the curve pass through the optimal point. Then interpolate between the minimum and the maximum multiplier.

The masses must be in strict order, from the minimum through the optimum to the maximum, or all three equal for a constant curve. The multipliers follow the same rule. A curve whose masses are all equal must have equal multipliers, because three different multipliers at one mass is not a curve.

## Properties

### MaxMass

> **MaxMass**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs#L27)

The mass beyond which the curve contributes nothing, in tonnes.

### MaxMultiplier

> **MaxMultiplier**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs#L36)

The multiplier at [`MinMass`](../wiki/DotNet.Ships.Interface.IMassCurve#minmass).

### MinMass

> **MinMass**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs#L21)

The mass at which performance reaches [`MaxMultiplier`](../wiki/DotNet.Ships.Interface.IMassCurve#maxmultiplier), in tonnes.

### MinMultiplier

> **MinMultiplier**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs#L30)

The multiplier at [`MaxMass`](../wiki/DotNet.Ships.Interface.IMassCurve#maxmass).

### OptMass

> **OptMass**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs:24](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs#L24)

The mass at which performance is exactly [`OptMultiplier`](../wiki/DotNet.Ships.Interface.IMassCurve#optmultiplier), in tonnes.

### OptMultiplier

> **OptMultiplier**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/IMassCurve.cs#L33)

The multiplier at [`OptMass`](../wiki/DotNet.Ships.Interface.IMassCurve#optmass).
