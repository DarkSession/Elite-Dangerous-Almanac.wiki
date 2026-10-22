[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / CoreSlots

# Interface: CoreSlots

Defined in: [src/ships/slots.ts:280](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L280)

The size of each of a hull's seven core-internal mounts.

## Remarks

Each value is the mount's class (size), `1`–`8`: the largest module that fits it.
Keys are the core *functions* ([CoreSlotType](../wiki/ships.TypeAlias.CoreSlotType)), not journal slot keys.

## Properties

### frameShiftDrive

> `readonly` **frameShiftDrive**: `number`

Defined in: [src/ships/slots.ts:286](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L286)

Frame shift drive mount size, 1–8.

***

### fuelTank

> `readonly` **fuelTank**: `number`

Defined in: [src/ships/slots.ts:294](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L294)

Main fuel-tank mount size, 1–8.

***

### lifeSupport

> `readonly` **lifeSupport**: `number`

Defined in: [src/ships/slots.ts:288](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L288)

Life-support mount size, 1–8.

***

### powerDistributor

> `readonly` **powerDistributor**: `number`

Defined in: [src/ships/slots.ts:290](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L290)

Power-distributor mount size, 1–8.

***

### powerPlant

> `readonly` **powerPlant**: `number`

Defined in: [src/ships/slots.ts:282](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L282)

Power-plant mount size, 1–8.

***

### sensors

> `readonly` **sensors**: `number`

Defined in: [src/ships/slots.ts:292](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L292)

Sensor mount size, 1–8 (journal slot `Radar`).

***

### thrusters

> `readonly` **thrusters**: `number`

Defined in: [src/ships/slots.ts:284](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/slots.ts#L284)

Thruster mount size, 1–8 (journal slot `MainEngines`).
