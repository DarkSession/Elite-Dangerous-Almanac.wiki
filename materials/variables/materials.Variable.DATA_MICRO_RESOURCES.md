[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / DATA\_MICRO\_RESOURCES

# Variable: DATA\_MICRO\_RESOURCES

> `const` **DATA\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-data.ts:32](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/fc8504839240b5e479d22aa005ea8a14f2ecb80f/typescript/src/materials/micro-resources-data.ts#L32)

Every data micro resource, in catalogue order.

## Remarks

Every record has `category: 'data'`. The array and its records are frozen.

## Example

```ts
import { DATA_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-data';

DATA_MICRO_RESOURCES.find((resource) => resource.symbol === 'nocdata')?.name; // -> 'NOC Data'
```
