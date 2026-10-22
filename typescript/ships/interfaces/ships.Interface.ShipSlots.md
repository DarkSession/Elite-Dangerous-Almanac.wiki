[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShipSlots

# Interface: ShipSlots

Defined in: [src/ships/slots.ts:355](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/slots.ts#L355)

A hull's full slot layout — the slot-bearing fields of a `Ship`, as `getShipSlots`
returns.

## Remarks

The armour mount is not listed here because it is not sized: a hull's armour options
are ordinary modules in `CORE_MODULES`, tied to the hull by their
[OutfittingModule.ship](../wiki/ships.Interface.OutfittingModule#ship) field. List them with `getBulkheadsForShip`.

## Properties

### core

> `readonly` **core**: [`CoreSlots`](../wiki/ships.Interface.CoreSlots)

Defined in: [src/ships/slots.ts:359](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/slots.ts#L359)

The seven core-internal sizes.

***

### hardpoints

> `readonly` **hardpoints**: readonly [`HardpointSlotSpec`](../wiki/ships.Interface.HardpointSlotSpec)[]

Defined in: [src/ships/slots.ts:361](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/slots.ts#L361)

Weapon hardpoints, largest first.

***

### optional

> `readonly` **optional**: readonly [`OptionalSlotSpec`](../wiki/ships.Interface.OptionalSlotSpec)[]

Defined in: [src/ships/slots.ts:365](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/slots.ts#L365)

Optional-internal mounts, largest first.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/slots.ts:357](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/slots.ts#L357)

Hull symbol, matching the registry's `Ship.symbol`.

***

### utility

> `readonly` **utility**: `number`

Defined in: [src/ships/slots.ts:363](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/slots.ts#L363)

Number of tiny utility mounts.
