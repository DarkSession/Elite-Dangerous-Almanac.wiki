[@elite-dangerous-almanac/core](../wiki/modules) / [ships/modules-all](../wiki/ships.modules-all) / ALL\_MODULES

# Variable: ALL\_MODULES

> `const` **ALL\_MODULES**: readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules-all.ts:42](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/ships/modules-all.ts#L42)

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

ALL_MODULES.find((m) => m.symbol === 'Hpt_PulseLaser_Fixed_Small')?.category; // -> 'hardpoint'
```
