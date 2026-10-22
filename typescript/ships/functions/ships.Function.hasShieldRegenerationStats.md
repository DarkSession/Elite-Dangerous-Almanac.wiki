[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / hasShieldRegenerationStats

# Function: hasShieldRegenerationStats()

> **hasShieldRegenerationStats**\<`T`\>(`module`): `module is T & ShieldRegenerationStats`

Defined in: [src/ships/module-capabilities.ts:235](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L235)

Test for both shield regeneration rates.

## Type Parameters

### T

`T` *extends* [`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats)

## Parameters

### module

`T` \| `null` \| `undefined`

A catalogue result or custom sparse record, including `null`.

## Returns

`module is T & ShieldRegenerationStats`

Whether both fields in [ShieldRegenerationStats](../wiki/ships.Interface.ShieldRegenerationStats) are numeric.

## Example

```ts
import type { OutfittingModule } from '@elite-dangerous-almanac/core/ships/modules';
declare const record: OutfittingModule | null;

import { hasShieldRegenerationStats } from '@elite-dangerous-almanac/core/ships/module-capabilities';

if (hasShieldRegenerationStats(record)) record.shieldRegenRate; // MJ/s
```
