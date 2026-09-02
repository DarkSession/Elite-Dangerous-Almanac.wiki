[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / Suit

# Interface: Suit

Defined in: [src/equipment/suits.ts:37](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L37)

One personal suit model sold by Pioneer Supplies.

## Properties

### assetsCapacity

> `readonly` **assetsCapacity**: `number`

Defined in: [src/equipment/suits.ts:59](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L59)

Backpack assets capacity in components.

***

### batteryCapacity

> `readonly` **batteryCapacity**: `number`

Defined in: [src/equipment/suits.ts:51](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L51)

Battery capacity in energy units, the pool the suit's tools draw from.

***

### boostAcceleration

> `readonly` **boostAcceleration**: `number`

Defined in: [src/equipment/suits.ts:55](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L55)

Jump-assist boost acceleration, the bare figure the panel shows, which has no unit.

***

### dataCapacity

> `readonly` **dataCapacity**: `number`

Defined in: [src/equipment/suits.ts:61](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L61)

Backpack data capacity in items.

***

### family

> `readonly` **family**: `string`

Defined in: [src/equipment/suits.ts:39](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L39)

Suit family without a grade suffix, e.g. `"utilitysuit"`.

***

### footstepAudibleRange

> `readonly` **footstepAudibleRange**: `number`

Defined in: [src/equipment/suits.ts:63](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L63)

How far footsteps carry, as a multiplier of the base audible range.

***

### goodsCapacity

> `readonly` **goodsCapacity**: `number`

Defined in: [src/equipment/suits.ts:57](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L57)

Backpack goods capacity in items.

***

### grades

> `readonly` **grades**: `Readonly`\<`Partial`\<`Record`\<`` `${EquipmentGrade}` ``, [`SuitGrade`](../wiki/equipment.Interface.SuitGrade)\>\>\>

Defined in: [src/equipment/suits.ts:76](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L76)

Available grade records, keyed by `"1"` through `"5"`.

#### Remarks

A grade changes exactly what [SuitGrade](../wiki/equipment.Interface.SuitGrade) carries — the four resistances,
shield strength, shield regeneration, the modification slots and the item symbol.
Every stat above is a property of the suit family and is the same at all five.

***

### health

> `readonly` **health**: `number`

Defined in: [src/equipment/suits.ts:47](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L47)

Suit health in health points, the pool the shield protects.

***

### losAnalysisRange

> `readonly` **losAnalysisRange**: `number`

Defined in: [src/equipment/suits.ts:65](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L65)

Line-of-sight analysis range in metres.

***

### losAnalysisTime

> `readonly` **losAnalysisTime**: `number`

Defined in: [src/equipment/suits.ts:67](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L67)

Seconds of line of sight the suit needs to complete an analysis.

***

### mass

> `readonly` **mass**: `number`

Defined in: [src/equipment/suits.ts:49](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L49)

Suit mass in kilograms.

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/suits.ts:41](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L41)

English display name, e.g. `"Maverick Suit"`.

***

### oxygenTime

> `readonly` **oxygenTime**: `number`

Defined in: [src/equipment/suits.ts:53](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L53)

Emergency air, in seconds of life support.

***

### primarySlots

> `readonly` **primarySlots**: `number`

Defined in: [src/equipment/suits.ts:43](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L43)

Number of primary-weapon slots.

***

### secondarySlots

> `readonly` **secondarySlots**: `number`

Defined in: [src/equipment/suits.ts:45](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/equipment/suits.ts#L45)

Number of secondary-weapon slots.
