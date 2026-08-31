[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-all](../wiki/ships.modules-all) / ALL\_MODULES

# Variable: ALL\_MODULES

> `const` **ALL\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-all.ts:43](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/modules-all.ts#L43)

Every outfitting module — the concatenation of `CORE_MODULES`,
`INTERNAL_MODULES`, `HARDPOINT_MODULES` and `UTILITY_MODULES`, in that order
(each in Frontier's registry order).

## Remarks

Filter on [OutfittingModule.category](../wiki/ships.Interface.OutfittingModule#category) to narrow it down after the fact —
though importing the single catalogue you need is cheaper, since it keeps the
others out of your bundle entirely.

## Example

```ts
import { ALL_MODULES } from '@elite-dangerous-almanac/core/ships/modules-all';

ALL_MODULES.length;                                          // -> 1194
ALL_MODULES.filter((m) => m.category === 'utility').length;  // -> 35
```
