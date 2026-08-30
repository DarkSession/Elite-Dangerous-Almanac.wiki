[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / Suit

# Interface: Suit

Defined in: [src/equipment/suits.ts:36](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/equipment/suits.ts#L36)

One personal suit model sold by Pioneer Supplies.

## Properties

### family

> `readonly` **family**: `string`

Defined in: [src/equipment/suits.ts:38](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/equipment/suits.ts#L38)

Suit family without a grade suffix, e.g. `"utilitysuit"`.

***

### grades

> `readonly` **grades**: `Readonly`\<`Partial`\<`Record`\<`` `${EquipmentGrade}` ``, [`SuitGrade`](../wiki/equipment.Interface.SuitGrade)\>\>\>

Defined in: [src/equipment/suits.ts:46](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/equipment/suits.ts#L46)

Available grade records, keyed by `"1"` through `"5"`.

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/suits.ts:40](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/equipment/suits.ts#L40)

English display name, e.g. `"Maverick Suit"`.

***

### primarySlots

> `readonly` **primarySlots**: `number`

Defined in: [src/equipment/suits.ts:42](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/equipment/suits.ts#L42)

Number of primary-weapon slots.

***

### secondarySlots

> `readonly` **secondarySlots**: `number`

Defined in: [src/equipment/suits.ts:44](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/equipment/suits.ts#L44)

Number of secondary-weapon slots.
