[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / Suit

# Interface: Suit

Defined in: [src/equipment/suits.ts:73](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L73)

One personal suit model sold by Pioneer Supplies.

## Properties

### assetsCapacity

> `readonly` **assetsCapacity**: `number`

Defined in: [src/equipment/suits.ts:100](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L100)

Backpack assets capacity in components.

***

### batteryCapacity

> `readonly` **batteryCapacity**: `number`

Defined in: [src/equipment/suits.ts:92](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L92)

Battery capacity in energy units, the pool the suit's tools draw from.

***

### boostAcceleration

> `readonly` **boostAcceleration**: `number`

Defined in: [src/equipment/suits.ts:96](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L96)

Jump-assist boost acceleration, the bare figure the panel shows, which has no unit.

***

### dataCapacity

> `readonly` **dataCapacity**: `number`

Defined in: [src/equipment/suits.ts:102](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L102)

Backpack data capacity in items.

***

### family

> `readonly` **family**: `string`

Defined in: [src/equipment/suits.ts:75](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L75)

Suit family without a grade suffix, e.g. `"utilitysuit"`.

***

### footstepAudibleRange

> `readonly` **footstepAudibleRange**: `number`

Defined in: [src/equipment/suits.ts:104](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L104)

How far footsteps carry, as a multiplier of the base audible range.

***

### goodsCapacity

> `readonly` **goodsCapacity**: `number`

Defined in: [src/equipment/suits.ts:98](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L98)

Backpack goods capacity in items.

***

### grades

> `readonly` **grades**: `Readonly`\<`Partial`\<`Record`\<`` `${EquipmentGrade}` ``, [`SuitGrade`](../wiki/equipment.Interface.SuitGrade)\>\>\>

Defined in: [src/equipment/suits.ts:117](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L117)

Available grade records, keyed by `"1"` through `"5"`.

#### Remarks

A grade changes exactly what [SuitGrade](../wiki/equipment.Interface.SuitGrade) carries — the four resistances,
shield strength, shield regeneration, the modification slots and the item symbol.
Every stat above is a property of the suit family and is the same at all five.

***

### health

> `readonly` **health**: `number`

Defined in: [src/equipment/suits.ts:88](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L88)

Suit health in health points, the pool the shield protects.

***

### losAnalysisRange

> `readonly` **losAnalysisRange**: `number`

Defined in: [src/equipment/suits.ts:106](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L106)

Line-of-sight analysis range in metres.

***

### losAnalysisTime

> `readonly` **losAnalysisTime**: `number`

Defined in: [src/equipment/suits.ts:108](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L108)

Seconds of line of sight the suit needs to complete an analysis.

***

### mass

> `readonly` **mass**: `number`

Defined in: [src/equipment/suits.ts:90](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L90)

Suit mass in kilograms.

***

### mounts

> `readonly` **mounts**: readonly [`PersonalMount`](../wiki/equipment.Interface.PersonalMount)[]

Defined in: [src/equipment/suits.ts:86](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L86)

Every weapon mount the suit carries, in the order the game lists them: the
primary mounts by their number, then the secondary mount.

#### Remarks

Count a kind by filtering:
`suit.mounts.filter((mount) => mount.kind === 'primary').length`.

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/suits.ts:77](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L77)

English display name, e.g. `"Maverick Suit"`.

***

### oxygenTime

> `readonly` **oxygenTime**: `number`

Defined in: [src/equipment/suits.ts:94](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L94)

Emergency air, in seconds of life support.
