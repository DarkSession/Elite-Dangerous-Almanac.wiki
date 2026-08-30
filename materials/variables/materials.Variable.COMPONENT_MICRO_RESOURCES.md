[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / COMPONENT\_MICRO\_RESOURCES

# Variable: COMPONENT\_MICRO\_RESOURCES

> `const` **COMPONENT\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-component.ts:32](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/materials/micro-resources-component.ts#L32)

All 33 component micro resources, in Frontier's registry order.

## Remarks

Every record has `category: 'component'`. The array and its records are frozen.

## Example

```ts
import { COMPONENT_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-component';

COMPONENT_MICRO_RESOURCES.length; // -> 33
```
