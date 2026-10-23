[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / hasWeaponDamageStats

# Function: hasWeaponDamageStats()

> **hasWeaponDamageStats**\<`T`\>(`module`): `module is T & WeaponDamageStats`

Defined in: [src/ships/module-capabilities.ts:259](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/module-capabilities.ts#L259)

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
