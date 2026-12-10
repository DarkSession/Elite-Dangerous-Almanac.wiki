[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / getCommodityByName

# Function: getCommodityByName()

> **getCommodityByName**(`name`, `commodities?`): [`Commodity`](../wiki/commodities.Interface.Commodity) \| `null`

Defined in: [src/commodities/commodities.ts:169](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/commodities/commodities.ts#L169)

Look up a commodity by its display name (case-insensitive).

## Parameters

### name

`string`

The display name as the market spells it, e.g. `"Lavian Brandy"`.
Leading/trailing whitespace and case are ignored, but matching is otherwise exact.

### commodities?

readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[] = `ALL_COMMODITIES`

Optional subset to search (see [getCommodityBySymbol](../wiki/commodities.Function.getCommodityBySymbol)).

## Returns

[`Commodity`](../wiki/commodities.Interface.Commodity) \| `null`

The matching [Commodity](../wiki/commodities.Interface.Commodity), or `null` if no commodity has that name.

## Throws

If `name` is present and not a string. A nullish
`name` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getCommodityByName } from '@elite-dangerous-almanac/core/commodities/commodities';

getCommodityByName('platinum')?.category; // -> 'Metals'
```
