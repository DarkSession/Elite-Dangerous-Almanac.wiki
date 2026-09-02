[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalTool

# Interface: PersonalTool

Defined in: [src/equipment/tools.ts:22](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L22)

One tool a Commander carries on foot.

## Remarks

A stat a tool does not have is absent rather than zero: only the Energylink
discharges and overloads, and only the Profile Analyser scans and clones.

Every power figure is in the same unit as [Suit.batteryCapacity](../wiki/equipment.Interface.Suit#batterycapacity), so a suit's
battery divided by a tool's per-second drain is the seconds of use it holds.

## Properties

### cloneDuration?

> `readonly` `optional` **cloneDuration?**: `number`

Defined in: [src/equipment/tools.ts:62](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L62)

Profile Analyser: seconds one profile clone takes.

***

### dischargeDuration?

> `readonly` `optional` **dischargeDuration?**: `number`

Defined in: [src/equipment/tools.ts:48](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L48)

Energylink: seconds one discharge lasts.

***

### dischargeRate?

> `readonly` `optional` **dischargeRate?**: `number`

Defined in: [src/equipment/tools.ts:46](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L46)

Energylink: battery charge drawn from a target, in MW per second.

***

### id

> `readonly` **id**: `string`

Defined in: [src/equipment/tools.ts:31](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L31)

This library's own id, e.g. `"arc-cutter"`.

#### Remarks

Frontier publishes no item symbol for a tool: a journal `SuitLoadout` names the
suit and its weapon mounts only. The id is therefore a library key, and joins to
no journal field.

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/tools.ts:40](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L40)

English display name, e.g. `"Arc Cutter"`.

#### Remarks

English only. No accepted source translates a tool name, so `i18n` publishes
none; the gap is tracked at
https://github.com/DarkSession/Elite-Dangerous-Almanac/issues/29.

***

### overloadPowerUsage?

> `readonly` `optional` **overloadPowerUsage?**: `number`

Defined in: [src/equipment/tools.ts:53](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L53)

Energylink: battery charge one overload costs, in MW. The Reduced Tool Battery
Consumption factor, named `toolEnergyDrain`, applies to this.

***

### powerUsage?

> `readonly` `optional` **powerUsage?**: `number`

Defined in: [src/equipment/tools.ts:58](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L58)

Battery charge the tool draws while it works, in MW per second. The Reduced Tool
Battery Consumption factor, named `toolEnergyDrain`, applies to this.

***

### rechargeRate?

> `readonly` `optional` **rechargeRate?**: `number`

Defined in: [src/equipment/tools.ts:44](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L44)

Energylink: battery charge delivered to a target, in MW per second.

***

### scanDuration?

> `readonly` `optional` **scanDuration?**: `number`

Defined in: [src/equipment/tools.ts:60](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L60)

Profile Analyser: seconds one profile scan takes.

***

### suitFamilies

> `readonly` **suitFamilies**: readonly `string`[]

Defined in: [src/equipment/tools.ts:42](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/tools.ts#L42)

Families of the suits that carry the tool, as [Suit.family](../wiki/equipment.Interface.Suit#family) spells them.
