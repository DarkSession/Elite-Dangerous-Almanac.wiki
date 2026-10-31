[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getShipSlots

# Function: getShipSlots()

> **getShipSlots**(`symbol`): [`ShipSlots`](../wiki/ships.Interface.ShipSlots) \| `null`

Defined in: [src/ships/ships.ts:245](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/ships.ts#L245)

A hull's slot layout as a self-contained [ShipSlots](../wiki/ships.Interface.ShipSlots), ready to feed
[enumerateSlots](../wiki/ships.Function.enumerateSlots).

## Parameters

### symbol

`string`

The internal identifier, e.g. `"Anaconda"`. Leading/trailing
whitespace and case are ignored.

## Returns

[`ShipSlots`](../wiki/ships.Interface.ShipSlots) \| `null`

The hull's slot layout, or `null` if no hull with that symbol is carried.
This is a projection of the slot-bearing fields already on [Ship](../wiki/ships.Interface.Ship), all four of
which every carried hull has, so a symbol that resolves always has a layout.

## Remarks

This is the **read-only** layout, for your own outfitting UI (feed it to
`enumerateSlots`). To assemble and edit an actual build — fit modules, engineer
them, read jump range — start a `ShipLoadout` instead and use its live
`slots()` / `slots('core')` views.

## Throws

If `symbol` is present and not a string. A nullish
`symbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getShipSlots } from '@elite-dangerous-almanac/core/ships/ships';

getShipSlots('anaconda')?.hardpoints;
// -> [{ size: 4 }, { size: 3 }, { size: 3 }, { size: 3 }, { size: 2 }, ...]
getShipSlots('LakonMiner')?.hardpoints[0];
// -> { size: 3, restriction: 'mining', name: 'LargeMiningHardpoint1' }
getShipSlots('Anaconda')?.optional?.at(-2);   // -> { size: 1, name: 'Slot14_Size1' }
getShipSlots('Sidewinder')?.optional?.at(-2); // -> { size: 1 } — the rules fit
```
