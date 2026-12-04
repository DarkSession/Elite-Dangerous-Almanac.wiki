[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / MobilityCapacitor

# Class: MobilityCapacitor

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/MobilityCapacitor.cs:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/MobilityCapacitor.cs#L36)

The ENG capacitor: speed and handling at a chosen ENG-pip allocation.

## Remarks

A hull publishes two endpoints for each of speed, pitch, roll and yaw: the figure at no ENG pips and the figure at four. The allocation interpolates linearly between them, and the fitted thruster's mass curves are applied to the result.

Boost does not move with the pips, so it is not reported here. It is on [`MobilityMetrics.Boost`](../wiki/DotNet.Ships.Record.MobilityMetrics#boost-1), along with the loaded mass and the two curve multipliers these figures share.

Reference implementations: EDCD/Coriolis and EDSY. The algorithm is ported as fact rather than as code. See `ATTRIBUTIONS.md` for credit and licence terms.

## Methods

### Metrics()

> `static` **Metrics**(`input`, `enginesPips?`): [`MobilityCapacitorMetrics`](../wiki/DotNet.Ships.Record.MobilityCapacitorMetrics)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/MobilityCapacitor.cs:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/MobilityCapacitor.cs#L61)

Calculates a loaded ship's speed and rotation rates at one ENG-pip allocation.

#### Parameters

##### input

[`MobilityInput`](../wiki/DotNet.Ships.Record.MobilityInput)

The same hull figures, loaded mass and fitted thrusters [`Mobility.Metrics`](../wiki/DotNet.Ships.Class.Mobility#metrics) takes.

##### enginesPips

`double` = `4`

The pips assigned to ENG, from zero through four. Fractional pips are accepted, because the game's own curve is continuous.

#### Returns

[`MobilityCapacitorMetrics`](../wiki/DotNet.Ships.Record.MobilityCapacitorMetrics)`?`

The metrics, or `null` when no thrusters are fitted. A mass above the thrusters' maximum answers zero performance rather than a fabricated curve value. At four pips every figure equals its [`MobilityMetrics`](../wiki/DotNet.Ships.Record.MobilityMetrics) counterpart.

#### Remarks

The pips are checked before the hull figures, so a bad allocation is reported first.

#### Exceptions

`ArgumentNullException`

`input` is `null`.

`ArgumentOutOfRangeException`

The allocation is outside zero through four, an input is not finite or is outside its documented range, or a thruster curve is not in the order [`IMassCurve`](../wiki/DotNet.Ships.Interface.IMassCurve) documents.
