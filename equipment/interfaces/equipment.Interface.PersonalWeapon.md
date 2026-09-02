[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalWeapon

# Interface: PersonalWeapon

Defined in: [src/equipment/weapons.ts:53](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L53)

One handheld weapon sold by Pioneer Supplies.

## Properties

### class

> `readonly` **class**: [`PersonalWeaponClass`](../wiki/equipment.TypeAlias.PersonalWeaponClass)

Defined in: [src/equipment/weapons.ts:63](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L63)

Weapon form factor.

***

### damageType

> `readonly` **damageType**: [`PersonalDamageType`](../wiki/equipment.TypeAlias.PersonalDamageType)

Defined in: [src/equipment/weapons.ts:67](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L67)

Base damage family.

***

### effectiveRange

> `readonly` **effectiveRange**: `number`

Defined in: [src/equipment/weapons.ts:79](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L79)

Nominal effective range in metres.

***

### engineeringType

> `readonly` **engineeringType**: [`PersonalWeaponEngineeringType`](../wiki/equipment.TypeAlias.PersonalWeaponEngineeringType)

Defined in: [src/equipment/weapons.ts:61](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L61)

Recipe suffix used when the journal omits a modification's weapon technology.

***

### fireMode

> `readonly` **fireMode**: [`PersonalFireMode`](../wiki/equipment.TypeAlias.PersonalFireMode)

Defined in: [src/equipment/weapons.ts:69](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L69)

Firing cycle.

***

### grades

> `readonly` **grades**: `Readonly`\<`Record`\<`` `${EquipmentGrade}` ``, [`PersonalWeaponGrade`](../wiki/equipment.Interface.PersonalWeaponGrade)\>\>

Defined in: [src/equipment/weapons.ts:97](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L97)

Grade records keyed by `"1"` through `"5"` — every weapon carries all five,
unlike [Suit.grades](../wiki/equipment.Interface.Suit#grades). Read one through
[getPersonalWeaponGrade](../wiki/equipment.Function.getPersonalWeaponGrade) to get the same nullable answer suits give.

***

### headshotMultiplier

> `readonly` **headshotMultiplier**: `number`

Defined in: [src/equipment/weapons.ts:77](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L77)

Headshot damage multiplier (`2` means 200%).

***

### magazineSize

> `readonly` **magazineSize**: `number`

Defined in: [src/equipment/weapons.ts:73](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L73)

Rounds loaded in one magazine.

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/weapons.ts:57](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L57)

English display name.

***

### rateOfFire

> `readonly` **rateOfFire**: `number`

Defined in: [src/equipment/weapons.ts:71](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L71)

Shots per second.

***

### reloadTime

> `readonly` **reloadTime**: [`ReloadTime`](../wiki/equipment.Interface.ReloadTime)

Defined in: [src/equipment/weapons.ts:91](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L91)

Seconds to reload the magazine with the stock weapon and with the Reload Speed
modification fitted. Reload Speed carries no modifier of its own: this pair is its
whole numeric effect, and it differs per weapon.

***

### reserveAmmo

> `readonly` **reserveAmmo**: `number`

Defined in: [src/equipment/weapons.ts:75](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L75)

Spare rounds carried before suit-capacity changes.

***

### scopeMagnification

> `readonly` **scopeMagnification**: [`ScopeMagnification`](../wiki/equipment.Interface.ScopeMagnification)

Defined in: [src/equipment/weapons.ts:85](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L85)

Aim-down-sights magnification with the stock sight and with the one the Scope
modification fits. Scope carries no modifier of its own: this pair is its whole
numeric effect, and it differs per weapon.

***

### slot

> `readonly` **slot**: [`PersonalWeaponSlot`](../wiki/equipment.TypeAlias.PersonalWeaponSlot)

Defined in: [src/equipment/weapons.ts:65](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L65)

Suit slot this weapon occupies.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/equipment/weapons.ts:55](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L55)

Frontier item id reported by journal loadout events.

***

### upgradeGroup

> `readonly` **upgradeGroup**: [`WeaponUpgradeGroup`](../wiki/equipment.TypeAlias.WeaponUpgradeGroup)

Defined in: [src/equipment/weapons.ts:59](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/equipment/weapons.ts#L59)

Manufacturer recipe family used for grade upgrades.
