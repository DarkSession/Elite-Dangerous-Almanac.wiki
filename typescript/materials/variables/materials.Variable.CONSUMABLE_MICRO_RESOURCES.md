[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / CONSUMABLE\_MICRO\_RESOURCES

# Variable: CONSUMABLE\_MICRO\_RESOURCES

> `const` **CONSUMABLE\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-consumable.ts:32](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/materials/micro-resources-consumable.ts#L32)

Every consumable micro resource, in Frontier's registry order.

## Remarks

Every record has `category: 'consumable'`. The array and its records are frozen.

## Example

```ts
import { CONSUMABLE_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-consumable';

CONSUMABLE_MICRO_RESOURCES.find((resource) => resource.symbol === 'healthpack')?.name; // -> 'Medkit'
```
