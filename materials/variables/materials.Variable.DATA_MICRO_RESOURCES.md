[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / DATA\_MICRO\_RESOURCES

# Variable: DATA\_MICRO\_RESOURCES

> `const` **DATA\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-data.ts:32](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6bfb9f530ceaf5a8e4c518c34e5a2057e781260f/typescript/src/materials/micro-resources-data.ts#L32)

All 125 data micro resources, in catalogue order.

## Remarks

Every record has `category: 'data'`. The array and its records are frozen.

## Example

```ts
import { DATA_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-data';

DATA_MICRO_RESOURCES.length; // -> 125
```
