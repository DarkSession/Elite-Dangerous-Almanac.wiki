[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / getMaterialByElementSymbol

# Function: getMaterialByElementSymbol()

> **getMaterialByElementSymbol**(`elementSymbol`, `materials?`): [`Material`](../wiki/materials.Interface.Material) \| `null`

Defined in: [src/materials/materials.ts:272](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/materials/materials.ts#L272)

Look up a raw material by its chemical element symbol (case-insensitive).

## Parameters

### elementSymbol

`string`

The element symbol, e.g. `"Fe"` or `"fe"`. Leading/trailing
whitespace and case are ignored.

### materials?

readonly [`Material`](../wiki/materials.Interface.Material)[] = `ALL_MATERIALS`

Optional subset to search (see [getMaterialBySymbol](../wiki/materials.Function.getMaterialBySymbol)).

## Returns

[`Material`](../wiki/materials.Interface.Material) \| `null`

The matching [Material](../wiki/materials.Interface.Material), or `null`. Only raw materials carry an
element symbol, so a manufactured or encoded subset never matches.

## Throws

If `elementSymbol` is present and not a string. A nullish
`elementSymbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getMaterialByElementSymbol } from '@elite-dangerous-almanac/core/materials/materials';

getMaterialByElementSymbol('fe')?.name; // -> 'Iron'
```
