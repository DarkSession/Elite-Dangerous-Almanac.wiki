[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ALL\_MATERIALS

# Variable: ALL\_MATERIALS

> `const` **ALL\_MATERIALS**: readonly [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials-all.ts:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/materials/materials-all.ts#L27)

Every material across every category, raw then manufactured then encoded.

## Example

```ts
import { ALL_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-all';

ALL_MATERIALS.find((material) => material.symbol === 'Iron')?.category; // -> 'raw'
```
