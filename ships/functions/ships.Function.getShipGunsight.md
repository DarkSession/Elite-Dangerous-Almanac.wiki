[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getShipGunsight

# Function: getShipGunsight()

> **getShipGunsight**(`shipSymbol`): [`ShipGunsight`](../wiki/ships.TypeAlias.ShipGunsight) \| `null`

Defined in: [src/ships/gunsights.ts:93](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/ships/gunsights.ts#L93)

Look up a hull's gunsight by its internal symbol, case-insensitively.

## Parameters

### shipSymbol

`string`

Hull symbol, e.g. `"SideWinder"`. Leading/trailing whitespace
and case are ignored.

## Returns

[`ShipGunsight`](../wiki/ships.TypeAlias.ShipGunsight) \| `null`

The deeply frozen gunsight, or `null` when the hull is unknown.

## Throws

If `shipSymbol` is present and not a string. A nullish value is
a miss, like any other unrecognised symbol.

## Example

```ts
import { getShipGunsight } from '@elite-dangerous-almanac/core/ships/gunsights';

getShipGunsight(' sidewinder ')?.length; // -> 2
getShipGunsight('not_a_ship'); // -> null
```
