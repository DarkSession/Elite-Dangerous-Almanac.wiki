[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ALL\_MATERIALS

# Variable: ALL\_MATERIALS

> `const` **ALL\_MATERIALS**: readonly [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials-all.ts:27](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/2eb584a5d7277eefab1452d550314f5721db5f55/typescript/src/materials/materials-all.ts#L27)

Every material across every category, raw then manufactured then encoded.

## Example

```ts
import { ALL_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-all';

ALL_MATERIALS.find((material) => material.symbol === 'Iron')?.category; // -> 'raw'
```
