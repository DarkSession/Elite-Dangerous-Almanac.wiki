[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ALL\_MICRO\_RESOURCES

# Variable: ALL\_MICRO\_RESOURCES

> `const` **ALL\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-all.ts:30](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/materials/micro-resources-all.ts#L30)

Every micro resource across every category — component, then consumable, then
data, then item.

## Example

```ts
import { ALL_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-all';

ALL_MICRO_RESOURCES.find((resource) => resource.symbol === 'graphene')?.category; // -> 'component'
```
