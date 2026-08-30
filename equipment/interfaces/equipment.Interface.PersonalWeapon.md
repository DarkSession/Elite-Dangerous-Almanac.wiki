[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalWeapon

# Interface: PersonalWeapon

Defined in: [src/equipment/weapons.ts:36](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L36)

One handheld weapon sold by Pioneer Supplies.

## Properties

### class

> `readonly` **class**: [`PersonalWeaponClass`](../wiki/equipment.TypeAlias.PersonalWeaponClass)

Defined in: [src/equipment/weapons.ts:46](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L46)

Weapon form factor.

***

### damageType

> `readonly` **damageType**: [`PersonalDamageType`](../wiki/equipment.TypeAlias.PersonalDamageType)

Defined in: [src/equipment/weapons.ts:50](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L50)

Base damage family.

***

### effectiveRange

> `readonly` **effectiveRange**: `number`

Defined in: [src/equipment/weapons.ts:62](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L62)

Nominal effective range in metres.

***

### engineeringType

> `readonly` **engineeringType**: [`PersonalWeaponEngineeringType`](../wiki/equipment.TypeAlias.PersonalWeaponEngineeringType)

Defined in: [src/equipment/weapons.ts:44](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L44)

Recipe suffix used when the journal omits a modification's weapon technology.

***

### fireMode

> `readonly` **fireMode**: [`PersonalFireMode`](../wiki/equipment.TypeAlias.PersonalFireMode)

Defined in: [src/equipment/weapons.ts:52](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L52)

Firing cycle.

***

### grades

> `readonly` **grades**: `Readonly`\<`Record`\<`` `${EquipmentGrade}` ``, [`PersonalWeaponGrade`](../wiki/equipment.Interface.PersonalWeaponGrade)\>\>

Defined in: [src/equipment/weapons.ts:68](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L68)

Grade records keyed by `"1"` through `"5"` — every weapon carries all five,
unlike [Suit.grades](../wiki/equipment.Interface.Suit#grades), and `equipment.test.ts` pins that. Read one through
[getPersonalWeaponGrade](../wiki/equipment.Function.getPersonalWeaponGrade) to get the same nullable answer suits give.

***

### headshotMultiplier

> `readonly` **headshotMultiplier**: `number`

Defined in: [src/equipment/weapons.ts:60](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L60)

Headshot damage multiplier (`2` means 200%).

***

### magazineSize

> `readonly` **magazineSize**: `number`

Defined in: [src/equipment/weapons.ts:56](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L56)

Rounds loaded in one magazine.

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/weapons.ts:40](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L40)

English display name.

***

### rateOfFire

> `readonly` **rateOfFire**: `number`

Defined in: [src/equipment/weapons.ts:54](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L54)

Shots per second.

***

### reserveAmmo

> `readonly` **reserveAmmo**: `number`

Defined in: [src/equipment/weapons.ts:58](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L58)

Spare rounds carried before suit-capacity changes.

***

### slot

> `readonly` **slot**: [`PersonalWeaponSlot`](../wiki/equipment.TypeAlias.PersonalWeaponSlot)

Defined in: [src/equipment/weapons.ts:48](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L48)

Suit slot this weapon occupies.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/equipment/weapons.ts:38](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L38)

Frontier item id reported by journal loadout events.

***

### upgradeGroup

> `readonly` **upgradeGroup**: [`WeaponUpgradeGroup`](../wiki/equipment.TypeAlias.WeaponUpgradeGroup)

Defined in: [src/equipment/weapons.ts:42](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/weapons.ts#L42)

Manufacturer recipe family used for grade upgrades.
