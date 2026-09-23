[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / hasPowerGenerationStats

# Function: hasPowerGenerationStats()

> **hasPowerGenerationStats**\<`T`\>(`module`): `module is T & PowerGenerationStats`

Defined in: [src/ships/module-capabilities.ts:151](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/module-capabilities.ts#L151)

Test for complete power-generation stats.

## Type Parameters

### T

`T` *extends* [`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats)

## Parameters

### module

`T` \| `null` \| `undefined`

A catalogue result or custom sparse record, including `null`.

## Returns

`module is T & PowerGenerationStats`

Whether both fields in [PowerGenerationStats](../wiki/ships.Interface.PowerGenerationStats) are numeric.

## Example

```ts
import type { OutfittingModule } from '@elite-dangerous-almanac/core/ships/modules';
declare const record: OutfittingModule | null;

import { hasPowerGenerationStats } from '@elite-dangerous-almanac/core/ships/module-capabilities';

if (hasPowerGenerationStats(record)) record.powerCapacity; // MW
```
