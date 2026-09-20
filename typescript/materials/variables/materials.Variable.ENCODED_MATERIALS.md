[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ENCODED\_MATERIALS

# Variable: ENCODED\_MATERIALS

> `const` **ENCODED\_MATERIALS**: readonly [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials-encoded.ts:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/materials/materials-encoded.ts#L31)

All encoded materials, sorted by line then grade.

## Remarks

Every record has `category: 'encoded'`. The array and its records are frozen.

## Example

```ts
import { ENCODED_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-encoded';

ENCODED_MATERIALS.find((m) => m.name === 'Datamined Wake Exceptions')?.grade; // -> 5
```
