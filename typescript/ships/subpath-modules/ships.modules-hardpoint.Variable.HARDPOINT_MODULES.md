[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-hardpoint](../wiki/ships.modules-hardpoint) / HARDPOINT\_MODULES

# Variable: HARDPOINT\_MODULES

> `const` **HARDPOINT\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-hardpoint.ts:40](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/ships/modules-hardpoint.ts#L40)

Every hardpoint module, in Frontier's registry order.

## Remarks

Every record has `category: 'hardpoint'`, added from the file it was read from
rather than repeated on every record. To keep the other three categories out of
your bundle, search this array directly — `HARDPOINT_MODULES.find((m) =>
m.symbol.toLowerCase() === wanted)`, lower-cased because a journal's symbols are —
rather than with the lookups in `./modules`, which default to the whole catalogue.

## Example

```ts
import { HARDPOINT_MODULES } from '@elite-dangerous-almanac/core/ships/modules-hardpoint';

HARDPOINT_MODULES.find((m) => m.symbol === 'Hpt_PulseLaser_Fixed_Small')?.mount; // -> 'Fixed'
HARDPOINT_MODULES.find((m) => m.familyId === 'beamLasers')?.name; // -> 'Beam Laser'
```
