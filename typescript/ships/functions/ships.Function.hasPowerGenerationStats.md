[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / hasPowerGenerationStats

# Function: hasPowerGenerationStats()

> **hasPowerGenerationStats**\<`T`\>(`module`): `module is T & PowerGenerationStats`

Defined in: [src/ships/module-capabilities.ts:151](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/module-capabilities.ts#L151)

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
