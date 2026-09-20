[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / PRE\_ENGINEERED\_MODULES

# Variable: PRE\_ENGINEERED\_MODULES

> `const` **PRE\_ENGINEERED\_MODULES**: readonly [`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant)[]

Defined in: [src/ships/pre-engineered.ts:169](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/typescript/src/ships/pre-engineered.ts#L169)

Every pre-engineered module variant, whether purchased, unlocked or awarded.

## Remarks

This catalogue omits pre-engineered Guardian module rewards whose variant details have
no traceable source. The gap is tracked at
https://github.com/DarkSession/Elite-Dangerous-Almanac/issues/224.

## Example

```ts
import { PRE_ENGINEERED_MODULES } from '@elite-dangerous-almanac/core/ships/pre-engineered';

PRE_ENGINEERED_MODULES[0];
// -> { symbol: 'Hpt_Mining_AbrBlstr_Fixed_Small', name: 'Abrasion Blaster',
//      blueprintSymbol: 'AbrasionBlaster_FarReaching', grade: 1,
//      acquisition: 'mercenary', mercCoinCost: 400 }
```
