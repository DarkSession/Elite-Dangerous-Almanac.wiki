[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ALL\_MATERIALS

# Variable: ALL\_MATERIALS

> `const` **ALL\_MATERIALS**: readonly [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials-all.ts:27](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/materials/materials-all.ts#L27)

Every material across every category, raw then manufactured then encoded.

## Example

```ts
import { ALL_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-all';

ALL_MATERIALS.find((material) => material.symbol === 'Iron')?.category; // -> 'raw'
```
