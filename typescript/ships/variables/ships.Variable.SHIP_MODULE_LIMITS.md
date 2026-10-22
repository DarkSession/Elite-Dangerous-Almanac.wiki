[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SHIP\_MODULE\_LIMITS

# Variable: SHIP\_MODULE\_LIMITS

> `const` **SHIP\_MODULE\_LIMITS**: `Readonly`\<`Record`\<[`ModuleLimitGroup`](../wiki/ships.TypeAlias.ModuleLimitGroup), `number`\>\>

Defined in: [src/ships/module-limits.ts:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/module-limits.ts#L29)

Base number of fitted modules allowed in each per-ship limit family.

## Remarks

Every value is a positive whole-module count. A fitted
[ModuleLimitIncrease](../wiki/ships.Interface.ModuleLimitIncrease) raises this base; use [calculateModuleLimits](../wiki/ships.Function.calculateModuleLimits) for
the effective allowance and current excess rather than adding grants yourself.

## Example

```ts
import { SHIP_MODULE_LIMITS } from '@elite-dangerous-almanac/core/ships/module-limits';

SHIP_MODULE_LIMITS.experimentalWeapon; // -> 4
```
