[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalWeapon

# Interface: PersonalWeapon

Defined in: [src/equipment/weapons.ts:45](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L45)

One handheld weapon sold by Pioneer Supplies.

## Properties

### class

> `readonly` **class**: [`PersonalWeaponClass`](../wiki/equipment.TypeAlias.PersonalWeaponClass)

Defined in: [src/equipment/weapons.ts:55](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L55)

Weapon form factor.

***

### damageType

> `readonly` **damageType**: [`PersonalDamageType`](../wiki/equipment.TypeAlias.PersonalDamageType)

Defined in: [src/equipment/weapons.ts:59](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L59)

Base damage family.

***

### effectiveRange

> `readonly` **effectiveRange**: `number`

Defined in: [src/equipment/weapons.ts:71](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L71)

Nominal effective range in metres.

***

### engineeringType

> `readonly` **engineeringType**: [`PersonalWeaponEngineeringType`](../wiki/equipment.TypeAlias.PersonalWeaponEngineeringType)

Defined in: [src/equipment/weapons.ts:53](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L53)

Recipe suffix used when the journal omits a modification's weapon technology.

***

### fireMode

> `readonly` **fireMode**: [`PersonalFireMode`](../wiki/equipment.TypeAlias.PersonalFireMode)

Defined in: [src/equipment/weapons.ts:61](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L61)

Firing cycle.

***

### grades

> `readonly` **grades**: `Readonly`\<`Record`\<`` `${EquipmentGrade}` ``, [`PersonalWeaponGrade`](../wiki/equipment.Interface.PersonalWeaponGrade)\>\>

Defined in: [src/equipment/weapons.ts:83](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L83)

Grade records keyed by `"1"` through `"5"` — every weapon carries all five,
unlike [Suit.grades](../wiki/equipment.Interface.Suit#grades), and `equipment.test.ts` pins that. Read one through
[getPersonalWeaponGrade](../wiki/equipment.Function.getPersonalWeaponGrade) to get the same nullable answer suits give.

***

### headshotMultiplier

> `readonly` **headshotMultiplier**: `number`

Defined in: [src/equipment/weapons.ts:69](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L69)

Headshot damage multiplier (`2` means 200%).

***

### magazineSize

> `readonly` **magazineSize**: `number`

Defined in: [src/equipment/weapons.ts:65](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L65)

Rounds loaded in one magazine.

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/weapons.ts:49](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L49)

English display name.

***

### rateOfFire

> `readonly` **rateOfFire**: `number`

Defined in: [src/equipment/weapons.ts:63](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L63)

Shots per second.

***

### reserveAmmo

> `readonly` **reserveAmmo**: `number`

Defined in: [src/equipment/weapons.ts:67](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L67)

Spare rounds carried before suit-capacity changes.

***

### scopeMagnification

> `readonly` **scopeMagnification**: [`ScopeMagnification`](../wiki/equipment.Interface.ScopeMagnification)

Defined in: [src/equipment/weapons.ts:77](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L77)

Aim-down-sights magnification with the stock sight and with the one the Scope
modification fits. Scope carries no modifier of its own: this pair is its whole
numeric effect, and it differs per weapon.

***

### slot

> `readonly` **slot**: [`PersonalWeaponSlot`](../wiki/equipment.TypeAlias.PersonalWeaponSlot)

Defined in: [src/equipment/weapons.ts:57](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L57)

Suit slot this weapon occupies.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/equipment/weapons.ts:47](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L47)

Frontier item id reported by journal loadout events.

***

### upgradeGroup

> `readonly` **upgradeGroup**: [`WeaponUpgradeGroup`](../wiki/equipment.TypeAlias.WeaponUpgradeGroup)

Defined in: [src/equipment/weapons.ts:51](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/weapons.ts#L51)

Manufacturer recipe family used for grade upgrades.
