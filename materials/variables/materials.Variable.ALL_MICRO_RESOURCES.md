[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ALL\_MICRO\_RESOURCES

# Variable: ALL\_MICRO\_RESOURCES

> `const` **ALL\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-all.ts:30](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/materials/micro-resources-all.ts#L30)

Every micro resource across every category — component, then consumable, then
data, then item.

## Example

```ts
import { ALL_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-all';

ALL_MICRO_RESOURCES.find((resource) => resource.symbol === 'graphene')?.category; // -> 'component'
```
