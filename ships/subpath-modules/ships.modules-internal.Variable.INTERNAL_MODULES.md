[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-internal](../wiki/ships.modules-internal) / INTERNAL\_MODULES

# Variable: INTERNAL\_MODULES

> `const` **INTERNAL\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-internal.ts:50](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/modules-internal.ts#L50)

All 484 modules in the `internal` outfitting category, in registry order.

## Remarks

Every record has `category: 'internal'`, added from the file it was read from
rather than repeated on every record. **The category is the registry's filing, not a
fitting rule**, so do not read a fit off it: `ModularCargoBayDoor` (family
`cargoHatches`) is the hull's built-in Cargo Hatch and goes in the fixed `CargoHatch`
mount alone; the fifteen Guardian hybrid power plants and distributors carry a core
[slot](../wiki/ships.Interface.OutfittingModule#slot) and fit only that core mount; and others
here reserve a restricted mount or a named hull. Ask
[ShipLoadout.modulesForSlot](../wiki/ships.Class.ShipLoadout#modulesforslot) what a mount
takes rather than filtering this array by size.

To keep the other three categories out of your bundle, search this array directly —
`INTERNAL_MODULES.find((m) => m.symbol.toLowerCase() === wanted)`, lower-cased because
a journal's symbols are — rather than with the lookups in `./modules`, which default
to all 1194 modules.

## Example

```ts
import { INTERNAL_MODULES } from '@elite-dangerous-almanac/core/ships/modules-internal';

INTERNAL_MODULES.length; // -> 484
INTERNAL_MODULES.filter((m) => m.familyId === 'cargoRacks').length; // -> 16
```
