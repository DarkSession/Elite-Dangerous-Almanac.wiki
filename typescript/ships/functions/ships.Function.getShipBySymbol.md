[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getShipBySymbol

# Function: getShipBySymbol()

> **getShipBySymbol**(`symbol`): [`Ship`](../wiki/ships.Interface.Ship) \| `null`

Defined in: [src/ships/ships.ts:187](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/ships.ts#L187)

Look up a ship by its internal symbol, case-insensitively.

## Parameters

### symbol

`string`

The internal identifier, e.g. `"Empire_Trader"`. Leading/trailing
whitespace and case are ignored, so the journal's lower-cased form
(`"empire_trader"`) resolves too.

## Returns

[`Ship`](../wiki/ships.Interface.Ship) \| `null`

The matching [Ship](../wiki/ships.Interface.Ship), or `null` if no hull has that symbol.

## Remarks

The hulls form one small, unsplit catalogue, so unlike module, material,
micro-resource and commodity lookups there is no useful subset argument to narrow.

## Throws

If `symbol` is present and not a string. A nullish
`symbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getShipBySymbol } from '@elite-dangerous-almanac/core/ships/ships';

getShipBySymbol('empire_trader')?.name; // -> 'Imperial Clipper'
```
