[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / sourcePurchaseFromLoadout

# Function: sourcePurchaseFromLoadout()

> **sourcePurchaseFromLoadout**(`event`): [`SourcePurchaseRecord`](../wiki/ships.Interface.SourcePurchaseRecord) \| `null`

Defined in: [src/ships/source-purchase.ts:91](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/source-purchase.ts#L91)

Capture the purchase figures from a journal `Loadout` event or SLEF data object.

## Parameters

### event

[`LoadoutEvent`](../wiki/ships.Interface.LoadoutEvent)

Source event to snapshot. No object in it is retained by reference.

## Returns

[`SourcePurchaseRecord`](../wiki/ships.Interface.SourcePurchaseRecord) \| `null`

A deeply frozen record, or `null` when the source states no credit figure at
all.

## Remarks

A malformed event that repeats an exactly spelled slot keeps the last entry.
[ShipLoadout.fromLoadout](../wiki/ships.Class.ShipLoadout#fromloadout) independently rejects duplicate mounts before
constructing a usable build.

No discount is inferred. One capture can mix purchases from several stations, omit
module values, or state a total that differs from its priced parts. The snapshot keeps
those facts visible instead of inventing one misleading percentage.

## Example

```ts
import type { LoadoutEvent } from '@elite-dangerous-almanac/core/ships/slef';
import { sourcePurchaseFromLoadout } from '@elite-dangerous-almanac/core/ships/source-purchase';

declare const event: LoadoutEvent;
const paid = sourcePurchaseFromLoadout(event);
paid?.rebuy; // captured rebuy, or null
```
