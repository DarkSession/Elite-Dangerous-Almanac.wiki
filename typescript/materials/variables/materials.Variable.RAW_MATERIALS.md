[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / RAW\_MATERIALS

# Variable: RAW\_MATERIALS

> `const` **RAW\_MATERIALS**: readonly [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials-raw.ts:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/materials/materials-raw.ts#L30)

Every raw material, sorted by line then grade.

## Remarks

Every record has `category: 'raw'`. The array and its records are frozen.

## Example

```ts
import { RAW_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-raw';

RAW_MATERIALS.find((m) => m.name === 'Iron')?.elementSymbol; // -> 'Fe'
```
