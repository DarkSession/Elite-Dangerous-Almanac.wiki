[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-hardpoint](../wiki/ships.modules-hardpoint) / HARDPOINT\_MODULES

# Variable: HARDPOINT\_MODULES

> `const` **HARDPOINT\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-hardpoint.ts:41](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/modules-hardpoint.ts#L41)

All 159 hardpoint modules, in Frontier's registry order.

## Remarks

Every record has `category: 'hardpoint'`, added from the file it was read from
rather than repeated on every record. To keep the other three categories out of
your bundle, search this array directly — `HARDPOINT_MODULES.find((m) =>
m.symbol.toLowerCase() === wanted)`, lower-cased because a journal's symbols are —
rather than with the lookups in `./modules`, which default to all 1194 modules.

## Example

```ts
import { HARDPOINT_MODULES } from '@elite-dangerous-almanac/core/ships/modules-hardpoint';

HARDPOINT_MODULES.length; // -> 159
HARDPOINT_MODULES.filter((m) => m.familyId === 'beamLasers').length; // -> 12
HARDPOINT_MODULES.filter((m) => m.mount === 'Turreted').length; // turreted variants
```
