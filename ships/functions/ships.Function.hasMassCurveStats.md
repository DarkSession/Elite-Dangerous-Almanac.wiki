[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / hasMassCurveStats

# Function: hasMassCurveStats()

> **hasMassCurveStats**\<`T`\>(`module`): `module is T & MassCurveStats`

Defined in: [src/ships/module-capabilities.ts:204](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/ships/module-capabilities.ts#L204)

Test for a complete three-point hull-mass performance curve.

## Type Parameters

### T

`T` *extends* [`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats)

## Parameters

### module

`T` \| `null` \| `undefined`

A catalogue result or custom sparse record, including `null`.

## Returns

`module is T & MassCurveStats`

Whether every field in [MassCurveStats](../wiki/ships.Interface.MassCurveStats) is numeric. Both thrusters
and shield generators satisfy this capability.

## Example

```ts
import type { OutfittingModule } from '@elite-dangerous-almanac/core/ships/modules';
declare const record: OutfittingModule | null;

import { hasMassCurveStats } from '@elite-dangerous-almanac/core/ships/module-capabilities';

if (hasMassCurveStats(record)) record.optMultiplier; // dimensionless
```
