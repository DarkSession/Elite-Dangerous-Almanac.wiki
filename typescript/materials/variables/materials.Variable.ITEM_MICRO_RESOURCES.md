[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ITEM\_MICRO\_RESOURCES

# Variable: ITEM\_MICRO\_RESOURCES

> `const` **ITEM\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-item.ts:32](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/typescript/src/materials/micro-resources-item.ts#L32)

Every item micro resource, in catalogue order.

## Remarks

Every record has `category: 'item'`. The array and its records are frozen.

## Example

```ts
import { ITEM_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-item';

ITEM_MICRO_RESOURCES.find((resource) => resource.symbol === 'castfossil')?.name; // -> 'Cast Fossil'
```
