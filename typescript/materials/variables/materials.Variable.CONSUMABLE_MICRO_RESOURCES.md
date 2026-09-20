[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / CONSUMABLE\_MICRO\_RESOURCES

# Variable: CONSUMABLE\_MICRO\_RESOURCES

> `const` **CONSUMABLE\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-consumable.ts:32](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/materials/micro-resources-consumable.ts#L32)

Every consumable micro resource, in Frontier's registry order.

## Remarks

Every record has `category: 'consumable'`. The array and its records are frozen.

## Example

```ts
import { CONSUMABLE_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-consumable';

CONSUMABLE_MICRO_RESOURCES.find((resource) => resource.symbol === 'healthpack')?.name; // -> 'Medkit'
```
