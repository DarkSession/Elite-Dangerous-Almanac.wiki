[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateModuleLimits

# Function: calculateModuleLimits()

> **calculateModuleLimits**(`modules`): readonly [`ModuleLimitUsage`](../wiki/ships.Interface.ModuleLimitUsage)[]

Defined in: [src/ships/module-limits.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/module-limits.ts#L80)

Resolve every per-ship module-count allowance for a fitted module list.

## Parameters

### modules

readonly [`ModuleLimitEntry`](../wiki/ships.Interface.ModuleLimitEntry)[]

Fitted modules reduced to their optional limit metadata. Every entry
carrying `limitGroup` consumes one place; every `limitIncrease` raises the named
allowance. Entries may carry both.

## Returns

readonly [`ModuleLimitUsage`](../wiki/ships.Interface.ModuleLimitUsage)[]

A deeply frozen usage record for every known family, in
[SHIP\_MODULE\_LIMITS](../wiki/ships.Variable.SHIP_MODULE_LIMITS) order.

## Remarks

This calculation reproduces EDSY's per-ship `limit` / `unlimit` model; see
[`ATTRIBUTIONS.md`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/ATTRIBUTIONS.md).

## Example

```ts
import { calculateModuleLimits } from '@elite-dangerous-almanac/core/ships/module-limits';

calculateModuleLimits([
  ...Array.from({ length: 5 }, () => ({ limitGroup: 'experimentalWeapon' as const })),
  { limitIncrease: { group: 'experimentalWeapon', amount: 1 } },
])[0];
// -> { group: 'experimentalWeapon', baseLimit: 4, increase: 1, limit: 5, count: 5, excess: 0 }
```
