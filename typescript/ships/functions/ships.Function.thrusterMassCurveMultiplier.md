[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / thrusterMassCurveMultiplier

# Function: thrusterMassCurveMultiplier()

> **thrusterMassCurveMultiplier**(`mass`, `thrusters`): `number`

Defined in: [src/ships/mobility.ts:130](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/mobility.ts#L130)

Resolve a thruster's performance multiplier at a loaded mass.

## Parameters

### mass

`number`

Loaded mass in tonnes.

### thrusters

[`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams)

The fitted thruster curve, post-engineering.

## Returns

`number`

The curve multiplier, or `0` above the thrusters' maximum supported mass.

## Throws

If mass or a curve value is not finite and non-negative, or
the curve masses or multipliers do not follow the ordering documented by
[ThrusterCurveParams](../wiki/ships.Interface.ThrusterCurveParams).

## Example

```ts
import { thrusterMassCurveMultiplier } from '@elite-dangerous-almanac/core/ships/mobility';

thrusterMassCurveMultiplier(48, {
  minMass: 24, optMass: 48, maxMass: 72,
  minMultiplier: 0.83, optMultiplier: 1, maxMultiplier: 1.03,
}); // -> 1
```
