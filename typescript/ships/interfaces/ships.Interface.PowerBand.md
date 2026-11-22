[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / PowerBand

# Interface: PowerBand

Defined in: [src/ships/power.ts:91](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/power.ts#L91)

One priority group's share of the power budget.

## Properties

### deployed

> `readonly` **deployed**: `number`

Defined in: [src/ships/power.ts:101](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/power.ts#L101)

This group's own draw with hardpoints deployed, in megawatts — everything in
[PowerBand.retracted](#retracted) plus the weapons, which only draw once the hardpoints
are out. Always ≥ `retracted`.

***

### deployedTotal

> `readonly` **deployedTotal**: `number`

Defined in: [src/ships/power.ts:105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/power.ts#L105)

Draw of this group and every higher-priority one, deployed, in megawatts.

***

### poweredDeployed

> `readonly` **poweredDeployed**: `boolean`

Defined in: [src/ships/power.ts:109](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/power.ts#L109)

Whether this group stays powered with hardpoints deployed.

***

### poweredRetracted

> `readonly` **poweredRetracted**: `boolean`

Defined in: [src/ships/power.ts:107](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/power.ts#L107)

Whether this group stays powered with hardpoints retracted.

***

### priority

> `readonly` **priority**: `number`

Defined in: [src/ships/power.ts:93](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/power.ts#L93)

The group number, `1`–`5`.

***

### retracted

> `readonly` **retracted**: `number`

Defined in: [src/ships/power.ts:95](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/power.ts#L95)

This group's own draw with hardpoints retracted, in megawatts.

***

### retractedTotal

> `readonly` **retractedTotal**: `number`

Defined in: [src/ships/power.ts:103](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/power.ts#L103)

Draw of this group and every higher-priority one, retracted, in megawatts.
