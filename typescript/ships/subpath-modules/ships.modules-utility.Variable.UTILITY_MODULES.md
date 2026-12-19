[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-utility](../wiki/ships.modules-utility) / UTILITY\_MODULES

# Variable: UTILITY\_MODULES

> `const` **UTILITY\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-utility.ts:38](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/modules-utility.ts#L38)

Every utility-mount module, in Frontier's registry order.

## Remarks

Every record has `category: 'utility'`, added from the file it was read from
rather than repeated on every record. To keep the other three categories out of
your bundle, search this array directly — `UTILITY_MODULES.find((m) =>
m.symbol.toLowerCase() === wanted)`, lower-cased because a journal's symbols are —
rather than with the lookups in `./modules`, which default to the whole catalogue.

## Example

```ts
import { UTILITY_MODULES } from '@elite-dangerous-almanac/core/ships/modules-utility';

UTILITY_MODULES.find((m) => m.familyId === 'shieldBoosters')?.symbol; // -> 'Hpt_ShieldBooster_Size0_Class1'
```
