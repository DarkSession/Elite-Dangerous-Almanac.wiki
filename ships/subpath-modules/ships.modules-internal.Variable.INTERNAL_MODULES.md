[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-internal](../wiki/ships.modules-internal) / INTERNAL\_MODULES

# Variable: INTERNAL\_MODULES

> `const` **INTERNAL\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-internal.ts:39](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/modules-internal.ts#L39)

All 484 optional internal modules, in registry order.

## Remarks

Every record has `category: 'internal'`, added from the file it was read from
rather than repeated on every record. To keep the other three categories out of
your bundle, search this array directly — `INTERNAL_MODULES.find((m) =>
m.symbol.toLowerCase() === wanted)`, lower-cased because a journal's symbols are —
rather than with the lookups in `./modules`, which default to all 1199 modules.

## Example

```ts
import { INTERNAL_MODULES } from '@elite-dangerous-almanac/core/ships/modules-internal';

INTERNAL_MODULES.length; // -> 484
INTERNAL_MODULES.filter((m) => m.familyId === 'cargoRacks').length; // -> 16
```
