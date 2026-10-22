[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / DATA\_MICRO\_RESOURCES

# Variable: DATA\_MICRO\_RESOURCES

> `const` **DATA\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-data.ts:32](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/materials/micro-resources-data.ts#L32)

Every data micro resource, in catalogue order.

## Remarks

Every record has `category: 'data'`. The array and its records are frozen.

## Example

```ts
import { DATA_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-data';

DATA_MICRO_RESOURCES.find((resource) => resource.symbol === 'nocdata')?.name; // -> 'NOC Data'
```
