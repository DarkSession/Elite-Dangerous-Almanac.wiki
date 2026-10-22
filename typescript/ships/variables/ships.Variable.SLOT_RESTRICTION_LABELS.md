[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SLOT\_RESTRICTION\_LABELS

# Variable: SLOT\_RESTRICTION\_LABELS

> `const` **SLOT\_RESTRICTION\_LABELS**: `Readonly`\<`Record`\<[`SlotRestriction`](../wiki/ships.TypeAlias.SlotRestriction), `string`\>\>

Defined in: [src/ships/slots.ts:104](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/ships/slots.ts#L104)

What each restriction accepts, as a short phrase fit for an outfitting UI.

## Remarks

This is the same wording `ShipLoadout.setModule` uses when it refuses a module, so
a label you show and the error a consumer sees cannot drift apart. It describes the
module *families* a mount takes; for the actual fitting records, call
`ShipLoadout.modulesForSlot`.

## Example

```ts
import { ShipLoadout } from '@elite-dangerous-almanac/core/ships/ship-loadout';
import { SLOT_RESTRICTION_LABELS } from '@elite-dangerous-almanac/core/ships/slots';

const slot = ShipLoadout.empty('LakonMiner').slots('hardpoint')[0]!;
slot.restriction && SLOT_RESTRICTION_LABELS[slot.restriction]; // -> 'mining tools'
```
