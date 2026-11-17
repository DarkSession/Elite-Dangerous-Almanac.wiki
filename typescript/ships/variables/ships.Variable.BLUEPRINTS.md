[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BLUEPRINTS

# Variable: BLUEPRINTS

> `const` **BLUEPRINTS**: `Readonly`\<`Record`\<`string`, [`Blueprint`](../wiki/ships.Interface.Blueprint)\>\>

Defined in: [src/ships/blueprints.ts:64](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/blueprints.ts#L64)

Every blueprint, keyed by Frontier symbol (e.g. `"FSD_LongRange"`). Each is a
[Blueprint](../wiki/ships.Interface.Blueprint) — its display `name` and its per-grade `grades`, where each grade
carries its `features` (modifiers) and optional converted `damageDistribution`.

## Example

```ts
import { BLUEPRINTS } from '@elite-dangerous-almanac/core/ships/blueprints';

BLUEPRINTS['FSD_LongRange']?.name;               // -> 'Increased range'
BLUEPRINTS['FSD_LongRange']?.grades['5']?.features;  // -> [{ label: 'Integrity', ... }, ...]
BLUEPRINTS['BeamLaser_ThermalPlasmaConversion']?.grades['5']?.damageDistribution;
// -> { thermal: 0.845, absolute: 0.155 }
```
