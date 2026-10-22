[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / mobilityCapacitorMetrics

# Function: mobilityCapacitorMetrics()

## Call Signature

> **mobilityCapacitorMetrics**(`input`): [`MobilityCapacitorMetrics`](../wiki/ships.Interface.MobilityCapacitorMetrics)

Defined in: [src/ships/mobility-capacitor.ts:89](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/mobility-capacitor.ts#L89)

Calculate a loaded ship's speed and rotation rates at one ENG-pip allocation.

### Parameters

#### input

[`MobilityCapacitorInput`](../wiki/ships.Interface.MobilityCapacitorInput) & `object`

The same hull figures, loaded mass and fitted thrusters
[mobilityMetrics](../wiki/ships.Function.mobilityMetrics) takes, plus the allocation to model.

### Returns

[`MobilityCapacitorMetrics`](../wiki/ships.Interface.MobilityCapacitorMetrics)

The [MobilityCapacitorMetrics](../wiki/ships.Interface.MobilityCapacitorMetrics), or `null` without thrusters. A mass
above the thrusters' maximum returns zero performance rather than a fabricated curve
value. At four pips every figure equals its [MobilityMetrics](../wiki/ships.Interface.MobilityMetrics) counterpart.

### Throws

If `enginesPips` is outside `[0, 4]`, an input is not finite or
is outside its documented range, or a thruster curve does not follow the ordering
[ThrusterCurveParams](../wiki/ships.Interface.ThrusterCurveParams) documents. The pips are checked before the hull figures,
so a bad allocation is reported first.

### Example

```ts
import { mobilityCapacitorMetrics } from '@elite-dangerous-almanac/core/ships/mobility-capacitor';

mobilityCapacitorMetrics({
  minimumSpeed: 100, maximumSpeed: 220, boost: 320,
  minPitch: 34, pitch: 42, minRoll: 110, roll: 110, minYaw: 16, yaw: 16,
  mass: 48,
  thrusters: {
    minMass: 24, optMass: 48, maxMass: 72,
    minMultiplier: 0.83, optMultiplier: 1, maxMultiplier: 1.03,
  },
  enginesPips: 2,
})?.speed; // -> 160
```

## Call Signature

> **mobilityCapacitorMetrics**(`input`): [`MobilityCapacitorMetrics`](../wiki/ships.Interface.MobilityCapacitorMetrics) \| `null`

Defined in: [src/ships/mobility-capacitor.ts:92](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/mobility-capacitor.ts#L92)

Calculate a loaded ship's speed and rotation rates at one ENG-pip allocation.

### Parameters

#### input

[`MobilityCapacitorInput`](../wiki/ships.Interface.MobilityCapacitorInput)

The same hull figures, loaded mass and fitted thrusters
[mobilityMetrics](../wiki/ships.Function.mobilityMetrics) takes, plus the allocation to model.

### Returns

[`MobilityCapacitorMetrics`](../wiki/ships.Interface.MobilityCapacitorMetrics) \| `null`

The [MobilityCapacitorMetrics](../wiki/ships.Interface.MobilityCapacitorMetrics), or `null` without thrusters. A mass
above the thrusters' maximum returns zero performance rather than a fabricated curve
value. At four pips every figure equals its [MobilityMetrics](../wiki/ships.Interface.MobilityMetrics) counterpart.

### Throws

If `enginesPips` is outside `[0, 4]`, an input is not finite or
is outside its documented range, or a thruster curve does not follow the ordering
[ThrusterCurveParams](../wiki/ships.Interface.ThrusterCurveParams) documents. The pips are checked before the hull figures,
so a bad allocation is reported first.

### Example

```ts
import { mobilityCapacitorMetrics } from '@elite-dangerous-almanac/core/ships/mobility-capacitor';

mobilityCapacitorMetrics({
  minimumSpeed: 100, maximumSpeed: 220, boost: 320,
  minPitch: 34, pitch: 42, minRoll: 110, roll: 110, minYaw: 16, yaw: 16,
  mass: 48,
  thrusters: {
    minMass: 24, optMass: 48, maxMass: 72,
    minMultiplier: 0.83, optMultiplier: 1, maxMultiplier: 1.03,
  },
  enginesPips: 2,
})?.speed; // -> 160
```
