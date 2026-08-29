[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / getMaterialBySymbol

# Function: getMaterialBySymbol()

> **getMaterialBySymbol**(`symbol`, `materials?`): [`Material`](../wiki/materials.Interface.Material) \| `null`

Defined in: [src/materials/materials.ts:218](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/materials/materials.ts#L218)

Look up a material by its Frontier symbol / journal id (case-insensitive).

Here, `symbol` is Frontier's internal item id for the material.

## Parameters

### symbol

`string`

The internal symbol, e.g. `"GridResistors"`, or the lower-cased
form the player journal reports (`"gridresistors"`). Leading/trailing whitespace
and case are ignored.

### materials?

readonly [`Material`](../wiki/materials.Interface.Material)[] = `ALL_MATERIALS`

Optional subset to search instead of all 146 materials —
`RAW_MATERIALS`, `MANUFACTURED_MATERIALS`, `ENCODED_MATERIALS`, or any array you
have filtered yourself. Omit it unless you specifically want to exclude the rest:
the indexed O(1) path is taken only when the argument is omitted or is
`ALL_MATERIALS` **by reference**, and every other array — a copy of that same
catalogue included — is scanned.

## Returns

[`Material`](../wiki/materials.Interface.Material) \| `null`

The matching [Material](../wiki/materials.Interface.Material), or `null` if no material has that symbol.

## Throws

If `symbol` is present and not a string. A nullish
`symbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getMaterialBySymbol } from '@elite-dangerous-almanac/core/materials/materials';

getMaterialBySymbol('temperedalloys')?.name; // -> 'Tempered Alloys'
```
