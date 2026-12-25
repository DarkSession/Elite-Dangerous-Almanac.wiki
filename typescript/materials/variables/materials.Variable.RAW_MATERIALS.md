[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / RAW\_MATERIALS

# Variable: RAW\_MATERIALS

> `const` **RAW\_MATERIALS**: readonly [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials-raw.ts:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/materials/materials-raw.ts#L30)

Every raw material, sorted by line then grade.

## Remarks

Every record has `category: 'raw'`. The array and its records are frozen.

## Example

```ts
import { RAW_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-raw';

RAW_MATERIALS.find((m) => m.name === 'Iron')?.elementSymbol; // -> 'Fe'
```
