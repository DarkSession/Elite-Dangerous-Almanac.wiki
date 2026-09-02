[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-core](../wiki/ships.modules-core) / CORE\_MODULES

# Variable: CORE\_MODULES

> `const` **CORE\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-core.ts:38](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/modules-core.ts#L38)

All 516 core internal modules, in Frontier's registry order.

## Remarks

Every record has `category: 'core'`, added from the file it was read from
rather than repeated on every record. To keep the other three categories out of
your bundle, search this array directly — `CORE_MODULES.find((m) =>
m.symbol.toLowerCase() === wanted)`, lower-cased because a journal's symbols are —
rather than with the lookups in `./modules`, which default to all 1194 modules.

## Example

```ts
import { CORE_MODULES } from '@elite-dangerous-almanac/core/ships/modules-core';

CORE_MODULES.length; // -> 516
```
