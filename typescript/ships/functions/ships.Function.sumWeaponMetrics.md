[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / sumWeaponMetrics

# Function: sumWeaponMetrics()

> **sumWeaponMetrics**(`metrics`): [`WeaponTotals`](../wiki/ships.Interface.WeaponTotals)

Defined in: [src/ships/weapons.ts:550](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/weapons.ts#L550)

Add several weapons' metrics together — a build's total firepower.

## Parameters

### metrics

readonly [`WeaponMetrics`](../wiki/ships.Interface.WeaponMetrics)[]

The per-weapon metrics to sum.

## Returns

[`WeaponTotals`](../wiki/ships.Interface.WeaponTotals)

The additive [WeaponTotals](../wiki/ships.Interface.WeaponTotals). An empty list returns zeroes.

## Example

```ts
import type { BuildMetrics } from '@elite-dangerous-almanac/core/ships/build-metrics';
import { sumWeaponMetrics } from '@elite-dangerous-almanac/core/ships/weapons';

declare const metrics: BuildMetrics;

sumWeaponMetrics(metrics.weaponMetrics().weapons.map((w) => w.metrics)).damagePerSecond;
```
