[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CoreSlots

# Interface: CoreSlots

Defined in: [src/ships/slots.ts:267](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L267)

The size of each of a hull's seven core-internal mounts.

## Remarks

Each value is the mount's class (size), `1`–`8`: the largest module that fits it.
Keys are the core *functions* ([CoreSlotType](../wiki/ships.TypeAlias.CoreSlotType)), not journal slot keys.

## Properties

### frameShiftDrive

> `readonly` **frameShiftDrive**: `number`

Defined in: [src/ships/slots.ts:273](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L273)

Frame shift drive mount size, 1–8.

***

### fuelTank

> `readonly` **fuelTank**: `number`

Defined in: [src/ships/slots.ts:281](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L281)

Main fuel-tank mount size, 1–8.

***

### lifeSupport

> `readonly` **lifeSupport**: `number`

Defined in: [src/ships/slots.ts:275](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L275)

Life-support mount size, 1–8.

***

### powerDistributor

> `readonly` **powerDistributor**: `number`

Defined in: [src/ships/slots.ts:277](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L277)

Power-distributor mount size, 1–8.

***

### powerPlant

> `readonly` **powerPlant**: `number`

Defined in: [src/ships/slots.ts:269](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L269)

Power-plant mount size, 1–8.

***

### sensors

> `readonly` **sensors**: `number`

Defined in: [src/ships/slots.ts:279](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L279)

Sensor mount size, 1–8 (journal slot `Radar`).

***

### thrusters

> `readonly` **thrusters**: `number`

Defined in: [src/ships/slots.ts:271](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/slots.ts#L271)

Thruster mount size, 1–8 (journal slot `MainEngines`).
