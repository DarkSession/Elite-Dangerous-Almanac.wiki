[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / getMicroResourceByName

# Function: getMicroResourceByName()

> **getMicroResourceByName**(`name`, `microResources?`): [`MicroResource`](../wiki/materials.Interface.MicroResource) \| `null`

Defined in: [src/materials/micro-resources.ts:150](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6bfb9f530ceaf5a8e4c518c34e5a2057e781260f/typescript/src/materials/micro-resources.ts#L150)

Look up a micro resource by its display name (case-insensitive).

## Parameters

### name

`string`

The display name as the catalogue spells it, e.g. `"Circuit Board"`.
Leading/trailing whitespace and case are ignored.

### microResources?

readonly [`MicroResource`](../wiki/materials.Interface.MicroResource)[] = `ALL_MICRO_RESOURCES`

Optional subset to search (see [getMicroResourceBySymbol](../wiki/materials.Function.getMicroResourceBySymbol)).

## Returns

[`MicroResource`](../wiki/materials.Interface.MicroResource) \| `null`

The matching [MicroResource](../wiki/materials.Interface.MicroResource), or `null` if no micro resource has
that name.

## Throws

If `name` is present and not a string. A nullish
`name` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getMicroResourceByName } from '@elite-dangerous-almanac/core/materials/micro-resources';

getMicroResourceByName('circuit board')?.symbol; // -> 'circuitboard'
```
