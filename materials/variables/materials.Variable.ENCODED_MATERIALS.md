[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ENCODED\_MATERIALS

# Variable: ENCODED\_MATERIALS

> `const` **ENCODED\_MATERIALS**: readonly [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials-encoded.ts:31](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/materials/materials-encoded.ts#L31)

All encoded materials, sorted by line then grade.

## Remarks

Every record has `category: 'encoded'`. The array and its records are frozen.

## Example

```ts
import { ENCODED_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-encoded';

ENCODED_MATERIALS.find((m) => m.name === 'Datamined Wake Exceptions')?.grade; // -> 5
```
