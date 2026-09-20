[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / Mobility

# Class: Mobility

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:125](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L125)

The data-free speed and handling arithmetic for a loaded ship, at full ENG. The figures are the hull's four-pip endpoints with the fitted thruster mass curves applied.

## Remarks

The ENG capacitor is a separate story with its own entry point, [`MobilityCapacitor`](../wiki/DotNet.Ships.Class.MobilityCapacitor), which interpolates the hull's zero-pip endpoints towards the four-pip ones before the same curves are applied.

Ported from EDCD/Coriolis and cross-checked against EDSY's mass-curve calculation. See `ATTRIBUTIONS.md` for credit and licence terms.

## Methods

### Metrics()

> `static` **Metrics**(`input`): [`MobilityMetrics`](../wiki/DotNet.Ships.Record.MobilityMetrics)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:165](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L165)

Calculates a loaded ship's top speed, boost speed and rotation rates at full ENG.

#### Parameters

##### input

[`MobilityInput`](../wiki/DotNet.Ships.Record.MobilityInput)

The hull figures, the loaded mass and the fitted thrusters.

#### Returns

[`MobilityMetrics`](../wiki/DotNet.Ships.Record.MobilityMetrics)`?`

The build's metrics, or `null` when no thrusters are fitted. A mass above the thrusters' maximum answers zero performance rather than a fabricated curve value.

#### Remarks

Speed, pitch, roll and yaw are the hull's four-pip endpoints with the fitted thruster's speed and rotation mass-curve multipliers applied. Boost is independent of the ENG allocation and uses the speed curve at the loaded mass, so it is the same figure whatever the pips.

A lower allocation is [`MobilityCapacitor.Metrics`](../wiki/DotNet.Ships.Class.MobilityCapacitor#metrics). It interpolates each figure from the hull's zero-pip endpoint towards the endpoint used here, and applies the same curves.

#### Exceptions

`ArgumentNullException`

`input` is `null`.

`ArgumentOutOfRangeException`

An input is not finite or is outside its documented range, or a thruster curve is not in the order [`IMassCurve`](../wiki/DotNet.Ships.Interface.IMassCurve) documents.

### ThrusterMassCurveMultiplier()

> `static` **ThrusterMassCurveMultiplier**(`mass`, `thrusters`): `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:138](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L138)

Resolves a thruster's performance multiplier at a loaded mass.

#### Parameters

##### mass

`double`

The loaded mass, in tonnes.

##### thrusters

[`ThrusterCurveParams`](../wiki/DotNet.Ships.Record.ThrusterCurveParams)

The fitted thruster curve, post-engineering.

#### Returns

`double`

The curve multiplier, and zero above the thrusters' maximum supported mass.

#### Exceptions

`ArgumentNullException`

`thrusters` is `null`.

`ArgumentOutOfRangeException`

The mass or a curve value is not finite and zero or more, or the curve masses or multipliers are not in the order [`IMassCurve`](../wiki/DotNet.Ships.Interface.IMassCurve) documents.
