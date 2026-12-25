[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalWeapon

# Interface: PersonalWeapon

Defined in: [src/equipment/weapons.ts:55](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L55)

One handheld weapon sold by Pioneer Supplies.

## Properties

### burstRateOfFire?

> `readonly` `optional` **burstRateOfFire?**: `number`

Defined in: [src/equipment/weapons.ts:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L87)

Rounds per second within one burst. Absent whenever `burstRounds` is.

***

### burstRounds?

> `readonly` `optional` **burstRounds?**: `number`

Defined in: [src/equipment/weapons.ts:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L85)

Rounds one trigger pull fires, spent from the magazine. Present only when
[PersonalWeapon.fireMode](#firemode) is `"burst"`, together with
[PersonalWeapon.burstRateOfFire](#burstrateoffire).

***

### class

> `readonly` **class**: [`PersonalWeaponClass`](../wiki/equipment.TypeAlias.PersonalWeaponClass)

Defined in: [src/equipment/weapons.ts:65](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L65)

Weapon form factor.

***

### damageType

> `readonly` **damageType**: [`PersonalDamageType`](../wiki/equipment.TypeAlias.PersonalDamageType)

Defined in: [src/equipment/weapons.ts:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L69)

Base damage family.

***

### effectiveRange

> `readonly` **effectiveRange**: `number`

Defined in: [src/equipment/weapons.ts:98](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L98)

Nominal effective range in metres.

***

### engineeringType

> `readonly` **engineeringType**: [`PersonalWeaponEngineeringType`](../wiki/equipment.TypeAlias.PersonalWeaponEngineeringType)

Defined in: [src/equipment/weapons.ts:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L63)

Recipe suffix used when the journal omits a modification's weapon technology.

***

### fireMode

> `readonly` **fireMode**: [`PersonalFireMode`](../wiki/equipment.TypeAlias.PersonalFireMode)

Defined in: [src/equipment/weapons.ts:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L71)

Firing cycle.

***

### grades

> `readonly` **grades**: `Readonly`\<`Record`\<`` `${EquipmentGrade}` ``, [`PersonalWeaponGrade`](../wiki/equipment.Interface.PersonalWeaponGrade)\>\>

Defined in: [src/equipment/weapons.ts:116](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L116)

Grade records keyed by `"1"` through `"5"` — every weapon carries all five,
unlike [Suit.grades](../wiki/equipment.Interface.Suit#grades). Read one through
[getPersonalWeaponGrade](../wiki/equipment.Function.getPersonalWeaponGrade) to get the same nullable answer suits give.

***

### headshotMultiplier

> `readonly` **headshotMultiplier**: `number`

Defined in: [src/equipment/weapons.ts:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L96)

Headshot damage multiplier (`2` means 200%).

***

### magazineSize

> `readonly` **magazineSize**: `number`

Defined in: [src/equipment/weapons.ts:92](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L92)

Rounds loaded in one magazine. A burst weapon spends
[PersonalWeapon.burstRounds](#burstrounds) of them per trigger pull.

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/weapons.ts:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L59)

English display name.

***

### projectiles?

> `readonly` `optional` **projectiles?**: `number`

Defined in: [src/equipment/weapons.ts:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L79)

Projectiles one round fires, each doing the full
[PersonalWeaponGrade.damage](../wiki/equipment.Interface.PersonalWeaponGrade#damage). Absent on every weapon that fires a single
projectile — only the Manticore Intimidator, a shotgun, carries it.

***

### rateOfFire

> `readonly` **rateOfFire**: `number`

Defined in: [src/equipment/weapons.ts:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L73)

Trigger pulls per second, so bursts per second on a burst weapon.

***

### reloadTime

> `readonly` **reloadTime**: [`ReloadTime`](../wiki/equipment.Interface.ReloadTime)

Defined in: [src/equipment/weapons.ts:110](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L110)

Seconds to reload the magazine with the stock weapon and with the Reload Speed
modification fitted. Reload Speed carries no modifier of its own: this pair is its
whole numeric effect, and it differs per weapon.

***

### reserveAmmo

> `readonly` **reserveAmmo**: `number`

Defined in: [src/equipment/weapons.ts:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L94)

Spare rounds carried before suit-capacity changes.

***

### scopeMagnification

> `readonly` **scopeMagnification**: [`ScopeMagnification`](../wiki/equipment.Interface.ScopeMagnification)

Defined in: [src/equipment/weapons.ts:104](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L104)

Aim-down-sights magnification with the stock sight and with the one the Scope
modification fits. Scope carries no modifier of its own: this pair is its whole
numeric effect, and it differs per weapon.

***

### slot

> `readonly` **slot**: [`PersonalWeaponSlot`](../wiki/equipment.TypeAlias.PersonalWeaponSlot)

Defined in: [src/equipment/weapons.ts:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L67)

Suit slot this weapon occupies.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/equipment/weapons.ts:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L57)

Frontier item id reported by journal loadout events.

***

### upgradeGroup

> `readonly` **upgradeGroup**: [`WeaponUpgradeGroup`](../wiki/equipment.TypeAlias.WeaponUpgradeGroup)

Defined in: [src/equipment/weapons.ts:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/equipment/weapons.ts#L61)

Manufacturer recipe family used for grade upgrades.
