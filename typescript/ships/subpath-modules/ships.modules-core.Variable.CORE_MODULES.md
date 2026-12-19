[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-core](../wiki/ships.modules-core) / CORE\_MODULES

# Variable: CORE\_MODULES

> `const` **CORE\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-core.ts:38](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/modules-core.ts#L38)

Every core internal module, in Frontier's registry order.

## Remarks

Every record has `category: 'core'`, added from the file it was read from
rather than repeated on every record. To keep the other three categories out of
your bundle, search this array directly — `CORE_MODULES.find((m) =>
m.symbol.toLowerCase() === wanted)`, lower-cased because a journal's symbols are —
rather than with the lookups in `./modules`, which default to the whole catalogue.

## Example

```ts
import { CORE_MODULES } from '@elite-dangerous-almanac/core/ships/modules-core';

CORE_MODULES.find((m) => m.symbol === 'Int_Powerplant_Size3_Class5')?.rating; // -> 'A'
```
