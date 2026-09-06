[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SLOT\_RESTRICTION\_LABELS

# Variable: SLOT\_RESTRICTION\_LABELS

> `const` **SLOT\_RESTRICTION\_LABELS**: `Readonly`\<`Record`\<[`SlotRestriction`](../wiki/ships.TypeAlias.SlotRestriction), `string`\>\>

Defined in: [src/ships/slots.ts:103](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/fc8504839240b5e479d22aa005ea8a14f2ecb80f/typescript/src/ships/slots.ts#L103)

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
