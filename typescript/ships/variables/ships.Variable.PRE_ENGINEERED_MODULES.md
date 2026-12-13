[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / PRE\_ENGINEERED\_MODULES

# Variable: PRE\_ENGINEERED\_MODULES

> `const` **PRE\_ENGINEERED\_MODULES**: readonly [`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant)[]

Defined in: [src/ships/pre-engineered.ts:164](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/pre-engineered.ts#L164)

Every pre-engineered module variant, whether purchased, unlocked or awarded.

## Example

```ts
import { PRE_ENGINEERED_MODULES } from '@elite-dangerous-almanac/core/ships/pre-engineered';

PRE_ENGINEERED_MODULES[0];
// -> { symbol: 'Hpt_Mining_AbrBlstr_Fixed_Small', name: 'Abrasion Blaster',
//      blueprintSymbol: 'AbrasionBlaster_FarReaching', grade: 1,
//      acquisition: 'mercenary', mercCoinCost: 400 }
```
