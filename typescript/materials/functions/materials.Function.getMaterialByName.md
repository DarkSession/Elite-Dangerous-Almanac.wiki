[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / getMaterialByName

# Function: getMaterialByName()

> **getMaterialByName**(`name`, `materials?`): [`Material`](../wiki/materials.Interface.Material) \| `null`

Defined in: [src/materials/materials.ts:246](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/materials/materials.ts#L246)

Look up a material by its display name (case-insensitive).

## Parameters

### name

`string`

The display name as the catalogue spells it, e.g. `"Grid Resistors"`.
Leading/trailing whitespace and case are ignored.

### materials?

readonly [`Material`](../wiki/materials.Interface.Material)[] = `ALL_MATERIALS`

Optional subset to search (see [getMaterialBySymbol](../wiki/materials.Function.getMaterialBySymbol)).

## Returns

[`Material`](../wiki/materials.Interface.Material) \| `null`

The matching [Material](../wiki/materials.Interface.Material), or `null` if no material has that name.

## Throws

If `name` is present and not a string. A nullish
`name` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getMaterialByName } from '@elite-dangerous-almanac/core/materials/materials';

getMaterialByName('imperial shielding')?.grade; // -> 5
```
