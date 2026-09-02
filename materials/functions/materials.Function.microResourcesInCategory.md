[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / microResourcesInCategory

# Function: microResourcesInCategory()

> **microResourcesInCategory**(`category`): [`MicroResource`](../wiki/materials.Interface.MicroResource)[]

Defined in: [src/materials/micro-resources.ts:178](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/materials/micro-resources.ts#L178)

Every micro resource in a given category, in catalogue order.

## Parameters

### category

`string`

The category to match, e.g. `'component'`. Leading/trailing
whitespace and case are ignored, like every other lookup here.

## Returns

[`MicroResource`](../wiki/materials.Interface.MicroResource)[]

A new array of matches (possibly empty).

## Throws

If `category` is present and not a string. A nullish
`category` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { microResourcesInCategory } from '@elite-dangerous-almanac/core/materials/micro-resources';

microResourcesInCategory('consumable')[0]?.name;     // -> 'Medkit'
microResourcesInCategory('Consumable')[0]?.name;     // -> 'Medkit'; case is ignored
```
