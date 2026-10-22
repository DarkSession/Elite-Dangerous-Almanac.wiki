[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / COMPONENT\_MICRO\_RESOURCES

# Variable: COMPONENT\_MICRO\_RESOURCES

> `const` **COMPONENT\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-component.ts:32](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/materials/micro-resources-component.ts#L32)

Every component micro resource, in Frontier's registry order.

## Remarks

Every record has `category: 'component'`. The array and its records are frozen.

## Example

```ts
import { COMPONENT_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-component';

COMPONENT_MICRO_RESOURCES.find((resource) => resource.symbol === 'graphene')?.name; // -> 'Graphene'
```
