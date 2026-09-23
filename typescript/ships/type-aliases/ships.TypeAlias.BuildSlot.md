[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BuildSlot

# Type Alias: BuildSlot

> **BuildSlot** = [`CoreBuildSlot`](../wiki/ships.Interface.CoreBuildSlot) \| [`HardpointBuildSlot`](../wiki/ships.Interface.HardpointBuildSlot) \| [`OptionalBuildSlot`](../wiki/ships.Interface.OptionalBuildSlot) \| [`SimpleBuildSlot`](../wiki/ships.Interface.SimpleBuildSlot)

Defined in: [src/ships/slots.ts:258](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/slots.ts#L258)

One mount on a hull — its stable key, kind-specific fields, and size.

Checking `kind` narrows `core` and `restriction`: core mounts always name their
[CoreSlotType](../wiki/ships.TypeAlias.CoreSlotType); hardpoint and optional restrictions cannot be mixed; utility,
armour, and cargo-hatch mounts carry neither field.

## Example

```ts
import { getShipSlots } from '@elite-dangerous-almanac/core/ships/ships';
import { enumerateSlots } from '@elite-dangerous-almanac/core/ships/slots';

const slot = enumerateSlots(getShipSlots('Anaconda')!)[0]!;
if (slot.kind === 'hardpoint') {
  slot.restriction; // HardpointRestriction | undefined
}
```
