[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / MANUFACTURED\_MATERIALS

# Variable: MANUFACTURED\_MATERIALS

> `const` **MANUFACTURED\_MATERIALS**: readonly [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials-manufactured.ts:32](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/typescript/src/materials/materials-manufactured.ts#L32)

All manufactured materials, sorted by line then grade.

## Remarks

Every record has `category: 'manufactured'`. The array and its records are frozen.

## Example

```ts
import { MANUFACTURED_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-manufactured';

MANUFACTURED_MATERIALS.find((m) => m.name === 'Imperial Shielding')?.grade;
// -> MaterialGrade.VeryRare (5)
```
