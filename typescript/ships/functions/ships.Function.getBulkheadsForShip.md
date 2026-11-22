[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getBulkheadsForShip

# Function: getBulkheadsForShip()

> **getBulkheadsForShip**(`ship`, `modules?`): [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

Defined in: [src/ships/modules.ts:977](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/modules.ts#L977)

Every bulkhead (armour) variant a given hull can be fitted with, in catalogue order.

## Parameters

### ship

`string`

The hull's display name as the registry spells it, e.g.
`"Anaconda"`. Leading/trailing whitespace and case are ignored, but matching is
otherwise exact.

### modules?

readonly [`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[] = `ALL_MODULES`

Optional subset to search (see [getModuleBySymbol](../wiki/ships.Function.getModuleBySymbol)). Bulkheads
live in `CORE_MODULES`; narrowing to any other category returns an empty array.

## Returns

[`OutfittingModule`](../wiki/ships.Interface.OutfittingModule)[]

The hull's bulkhead modules — five variants, or six on a hull whose stock
alloy has its own `_Grade1_Default` record (the Caspian Explorer, the Anaconda Mk II) —
or an empty array if none are carried for that hull. The input array is not modified.

## Remarks

Bulkheads are the only hull-specific module; everything else fits by slot size, so
this does *not* answer "what else can this hull carry" — that is slot layout, which the
hull's own record carries. Reach it with [getShipByName](../wiki/ships.Function.getShipByName), which takes the same
display name as this function; [getShipSlots](../wiki/ships.Function.getShipSlots) is the same layout keyed by
[Ship.symbol](../wiki/ships.Interface.Ship#symbol) instead, and the two differ for most hulls (`"Viper Mk III"` is the
record `"Viper"`).

## Throws

If `ship` is present and not a string. A nullish
`ship` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getBulkheadsForShip } from '@elite-dangerous-almanac/core/ships/modules';

getBulkheadsForShip('Anaconda').map((m) => m.name);
// -> [ 'Lightweight Alloy', 'Reinforced Alloy', 'Military Grade Composite',
//      'Mirrored Surface Composite', 'Reactive Surface Composite' ]
```
