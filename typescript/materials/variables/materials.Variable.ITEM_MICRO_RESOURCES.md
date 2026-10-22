[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ITEM\_MICRO\_RESOURCES

# Variable: ITEM\_MICRO\_RESOURCES

> `const` **ITEM\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-item.ts:32](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/materials/micro-resources-item.ts#L32)

Every item micro resource, in catalogue order.

## Remarks

Every record has `category: 'item'`. The array and its records are frozen.

## Example

```ts
import { ITEM_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-item';

ITEM_MICRO_RESOURCES.find((resource) => resource.symbol === 'castfossil')?.name; // -> 'Cast Fossil'
```
