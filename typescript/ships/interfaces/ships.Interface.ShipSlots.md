[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShipSlots

# Interface: ShipSlots

Defined in: [src/ships/slots.ts:366](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L366)

A hull's full slot layout — the slot-bearing fields of a `Ship`, as `getShipSlots`
returns.

## Remarks

The armour mount is not listed here because it is not sized: a hull's armour options
are ordinary modules in `CORE_MODULES`, tied to the hull by their
[OutfittingModule.ship](../wiki/ships.Interface.OutfittingModule#ship) field. List them with `getBulkheadsForShip`.

## Properties

### core

> `readonly` **core**: [`CoreSlots`](../wiki/ships.Interface.CoreSlots)

Defined in: [src/ships/slots.ts:370](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L370)

The seven core-internal sizes.

***

### hardpoints

> `readonly` **hardpoints**: readonly [`HardpointSlotSpec`](../wiki/ships.Interface.HardpointSlotSpec)[]

Defined in: [src/ships/slots.ts:372](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L372)

Weapon hardpoints, largest first.

***

### optional

> `readonly` **optional**: readonly [`OptionalSlotSpec`](../wiki/ships.Interface.OptionalSlotSpec)[]

Defined in: [src/ships/slots.ts:376](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L376)

Optional-internal mounts, largest first.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/slots.ts:368](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L368)

Hull symbol, matching the registry's `Ship.symbol`.

***

### utility

> `readonly` **utility**: `number`

Defined in: [src/ships/slots.ts:374](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L374)

Number of tiny utility mounts.
