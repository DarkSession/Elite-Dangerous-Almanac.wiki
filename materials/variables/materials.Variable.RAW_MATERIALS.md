[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / RAW\_MATERIALS

# Variable: RAW\_MATERIALS

> `const` **RAW\_MATERIALS**: readonly [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials-raw.ts:31](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/abc72da740b97eabc33e5ef89b14780a642729df/typescript/src/materials/materials-raw.ts#L31)

All 28 raw materials, sorted by line then grade.

## Remarks

Every record has `category: 'raw'`. The array and its records are frozen.

## Example

```ts
import { RAW_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-raw';

RAW_MATERIALS.length; // -> 28
RAW_MATERIALS.find((m) => m.name === 'Iron')?.elementSymbol; // -> 'Fe'
```
