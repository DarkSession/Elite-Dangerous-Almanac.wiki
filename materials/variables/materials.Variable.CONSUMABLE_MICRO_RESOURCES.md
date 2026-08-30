[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / CONSUMABLE\_MICRO\_RESOURCES

# Variable: CONSUMABLE\_MICRO\_RESOURCES

> `const` **CONSUMABLE\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-consumable.ts:32](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/materials/micro-resources-consumable.ts#L32)

All 6 consumable micro resources, in Frontier's registry order.

## Remarks

Every record has `category: 'consumable'`. The array and its records are frozen.

## Example

```ts
import { CONSUMABLE_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-consumable';

CONSUMABLE_MICRO_RESOURCES.length; // -> 6
```
