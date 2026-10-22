[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / armourMetrics

# Function: armourMetrics()

> **armourMetrics**(`input`): [`ArmourMetrics`](../wiki/ships.Interface.ArmourMetrics)

Defined in: [src/ships/armour.ts:167](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/armour.ts#L167)

Everything an outfitting screen shows about a build's armour.

## Parameters

### input

[`ArmourInput`](../wiki/ships.Interface.ArmourInput)

The hull's base armour, the fitted bulkhead, and any hull and module
reinforcement packages.

## Returns

[`ArmourMetrics`](../wiki/ships.Interface.ArmourMetrics)

The [ArmourMetrics](../wiki/ships.Interface.ArmourMetrics).

## Example

```ts
import { armourMetrics } from '@elite-dangerous-almanac/core/ships/armour';

const hull = armourMetrics({
  baseArmour: 525,
  bulkhead: { hullBoost: 0.8, kineticResistance: -0.2, explosiveResistance: -0.4 },
});
hull.hitPoints;                   // -> 945
hull.resistances.kinetic;         // -> -0.2 (lightweight alloy is kinetically weak)
hull.effectiveHitPoints.kinetic;  // -> 787.5
```
