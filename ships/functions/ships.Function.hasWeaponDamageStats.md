[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / hasWeaponDamageStats

# Function: hasWeaponDamageStats()

> **hasWeaponDamageStats**\<`T`\>(`module`): `module is T & WeaponDamageStats`

Defined in: [src/ships/module-capabilities.ts:259](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/module-capabilities.ts#L259)

Test for a concrete weapon/tool damage figure.

## Type Parameters

### T

`T` *extends* [`OutfittingModuleStats`](../wiki/ships.Interface.OutfittingModuleStats)

## Parameters

### module

`T` \| `null` \| `undefined`

A catalogue result or custom sparse record, including `null`.

## Returns

`module is T & WeaponDamageStats`

Whether `damage` is numeric, narrowing to [WeaponDamageStats](../wiki/ships.Interface.WeaponDamageStats).
Other firing fields stay optional because continuous-fire and ammunition-free
weapons legitimately omit different stats.

## Example

```ts
import type { OutfittingModule } from '@elite-dangerous-almanac/core/ships/modules';
declare const record: OutfittingModule | null;

import { hasWeaponDamageStats } from '@elite-dangerous-almanac/core/ships/module-capabilities';
import { weaponMetrics } from '@elite-dangerous-almanac/core/ships/weapons';

if (hasWeaponDamageStats(record)) weaponMetrics(record);
```
