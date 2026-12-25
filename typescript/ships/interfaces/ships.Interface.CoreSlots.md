[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CoreSlots

# Interface: CoreSlots

Defined in: [src/ships/slots.ts:283](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L283)

The size of each of a hull's seven core-internal mounts.

## Remarks

Each value is the mount's class (size), `1`–`8`: the largest module that fits it.
Keys are the core *functions* ([CoreSlotType](../wiki/ships.TypeAlias.CoreSlotType)), not journal slot keys.

## Properties

### frameShiftDrive

> `readonly` **frameShiftDrive**: `number`

Defined in: [src/ships/slots.ts:289](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L289)

Frame shift drive mount size, 1–8.

***

### fuelTank

> `readonly` **fuelTank**: `number`

Defined in: [src/ships/slots.ts:297](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L297)

Main fuel-tank mount size, 1–8.

***

### lifeSupport

> `readonly` **lifeSupport**: `number`

Defined in: [src/ships/slots.ts:291](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L291)

Life-support mount size, 1–8.

***

### powerDistributor

> `readonly` **powerDistributor**: `number`

Defined in: [src/ships/slots.ts:293](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L293)

Power-distributor mount size, 1–8.

***

### powerPlant

> `readonly` **powerPlant**: `number`

Defined in: [src/ships/slots.ts:285](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L285)

Power-plant mount size, 1–8.

***

### sensors

> `readonly` **sensors**: `number`

Defined in: [src/ships/slots.ts:295](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L295)

Sensor mount size, 1–8 (journal slot `Radar`).

***

### thrusters

> `readonly` **thrusters**: `number`

Defined in: [src/ships/slots.ts:287](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/slots.ts#L287)

Thruster mount size, 1–8 (journal slot `MainEngines`).
