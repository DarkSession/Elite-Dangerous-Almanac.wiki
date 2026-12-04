[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / hasPowerDistributorStats

# Function: hasPowerDistributorStats()

> **hasPowerDistributorStats**\<`T`\>(`module`): `module is T & PowerDistributorStats`

Defined in: [src/ships/module-capabilities.ts:172](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/module-capabilities.ts#L172)

Test for all three power-distributor capacitor stat pairs.

## Type Parameters

### T

`T` *extends* [`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats)

## Parameters

### module

`T` \| `null` \| `undefined`

A catalogue result or custom sparse record, including `null`.

## Returns

`module is T & PowerDistributorStats`

Whether every field in [PowerDistributorStats](../wiki/ships.Interface.PowerDistributorStats) is numeric.

## Example

```ts
import type { OutfittingModule } from '@elite-dangerous-almanac/core/ships/modules';
declare const record: OutfittingModule | null;

import { hasPowerDistributorStats } from '@elite-dangerous-almanac/core/ships/module-capabilities';

if (hasPowerDistributorStats(record)) record.weaponsRecharge; // MJ/s
```
