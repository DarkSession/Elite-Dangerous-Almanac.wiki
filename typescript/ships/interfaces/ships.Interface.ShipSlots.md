[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShipSlots

# Interface: ShipSlots

Defined in: [src/ships/slots.ts:334](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L334)

A hull's full slot layout — the slot-bearing fields of a `Ship`, as `getShipSlots`
returns.

## Remarks

The armour mount is not listed here because it is not sized: a hull's armour options
are ordinary modules in `CORE_MODULES`, tied to the hull by their
[OutfittingModule.ship](../wiki/ships.Interface.OutfittingModule#ship) field. List them with `getBulkheadsForShip`.

## Properties

### core

> `readonly` **core**: [`CoreSlots`](../wiki/ships.Interface.CoreSlots)

Defined in: [src/ships/slots.ts:338](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L338)

The seven core-internal sizes.

***

### hardpoints

> `readonly` **hardpoints**: readonly [`HardpointSlotSpec`](../wiki/ships.Interface.HardpointSlotSpec)[]

Defined in: [src/ships/slots.ts:340](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L340)

Weapon hardpoints, largest first.

***

### optional

> `readonly` **optional**: readonly [`OptionalSlotSpec`](../wiki/ships.Interface.OptionalSlotSpec)[]

Defined in: [src/ships/slots.ts:344](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L344)

Optional-internal mounts, largest first.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/slots.ts:336](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L336)

Hull symbol, matching the registry's `Ship.symbol`.

***

### utility

> `readonly` **utility**: `number`

Defined in: [src/ships/slots.ts:342](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L342)

Number of tiny utility mounts.
