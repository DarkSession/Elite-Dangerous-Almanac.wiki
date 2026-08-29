[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-utility](../wiki/ships.modules-utility) / UTILITY\_MODULES

# Variable: UTILITY\_MODULES

> `const` **UTILITY\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-utility.ts:39](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/modules-utility.ts#L39)

All 35 utility-mount modules, in Frontier's registry order.

## Remarks

Every record has `category: 'utility'`, added from the file it was read from
rather than repeated on every record. To keep the other three categories out of
your bundle, search this array directly — `UTILITY_MODULES.find((m) =>
m.symbol.toLowerCase() === wanted)`, lower-cased because a journal's symbols are —
rather than with the lookups in `./modules`, which default to all 1199 modules.

## Example

```ts
import { UTILITY_MODULES } from '@elite-dangerous-almanac/core/ships/modules-utility';

UTILITY_MODULES.length; // -> 35
UTILITY_MODULES.filter((m) => m.familyId === 'shieldBoosters').length; // -> 5
```
