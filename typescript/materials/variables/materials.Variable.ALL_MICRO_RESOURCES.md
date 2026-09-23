[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / ALL\_MICRO\_RESOURCES

# Variable: ALL\_MICRO\_RESOURCES

> `const` **ALL\_MICRO\_RESOURCES**: readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources-all.ts:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/materials/micro-resources-all.ts#L30)

Every micro resource across every category — component, then consumable, then
data, then item.

## Example

```ts
import { ALL_MICRO_RESOURCES } from '@elite-dangerous-almanac/core/materials/micro-resources-all';

ALL_MICRO_RESOURCES.find((resource) => resource.symbol === 'graphene')?.category; // -> 'component'
```
