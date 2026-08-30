[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / CONSUMABLE\_MICRO\_RESOURCES

# Variable: CONSUMABLE\_MICRO\_RESOURCES

> `const` **CONSUMABLE\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-consumable.ts:32](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/materials/micro-resources-consumable.ts#L32)

All 6 consumable micro resources, in Frontier's registry order.

## Remarks

Every record has `category: 'consumable'`. The array and its records are frozen.

## Example

```ts
import { CONSUMABLE_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-consumable';

CONSUMABLE_MICRO_RESOURCES.length; // -> 6
```
