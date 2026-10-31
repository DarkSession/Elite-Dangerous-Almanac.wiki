[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / materialsInLine

# Function: materialsInLine()

> **materialsInLine**(`line`): [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials.ts:333](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/materials/materials.ts#L333)

Every material in a given line, in catalogue order.

## Parameters

### line

`string`

The line to match, e.g. `MaterialLine.Chemical`. A plain string of
the line's value works too: leading/trailing whitespace and case are ignored, like
every other lookup here.

## Returns

[`Material`](../wiki/materials.Interface.Material)[]

A new array of matches (possibly empty).

## Throws

If `line` is present and not a string. A nullish
`line` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { MaterialLine, materialsInLine } from '@elite-dangerous-almanac/core/materials/materials';

materialsInLine(MaterialLine.Chemical).map((m) => m.grade); // -> [1, 2, 3, 4, 5]
```
