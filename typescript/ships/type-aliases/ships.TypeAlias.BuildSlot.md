[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BuildSlot

# Type Alias: BuildSlot

> **BuildSlot** = [`CoreBuildSlot`](../wiki/ships.Interface.CoreBuildSlot) \| [`HardpointBuildSlot`](../wiki/ships.Interface.HardpointBuildSlot) \| [`OptionalBuildSlot`](../wiki/ships.Interface.OptionalBuildSlot) \| [`SimpleBuildSlot`](../wiki/ships.Interface.SimpleBuildSlot)

Defined in: [src/ships/slots.ts:274](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L274)

One mount on a hull — its stable key, kind-specific fields, and size.

Checking `kind` narrows `core`, `restriction` and `alsoTakes`: core mounts always name
their [CoreSlotType](../wiki/ships.TypeAlias.CoreSlotType); hardpoint and optional restrictions cannot be mixed; only a
hardpoint or an optional mount can carry `alsoTakes`; utility, armour, and cargo-hatch
mounts carry none of the three fields.

## Example

```ts
import { getShipSlots } from '@elite-dangerous-almanac/core/ships/ships';
import { enumerateSlots } from '@elite-dangerous-almanac/core/ships/slots';

const slot = enumerateSlots(getShipSlots('Anaconda')!)[0]!;
if (slot.kind === 'hardpoint') {
  slot.restriction; // HardpointRestriction | undefined
}
```
