[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalWeaponMetrics

# Interface: PersonalWeaponMetrics

Defined in: [src/equipment/weapons.ts:201](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/equipment/weapons.ts#L201)

What one handheld weapon does per second at a grade, sustained and unsustained.

## Remarks

Frozen, so a result can be held and shared without a defensive copy.

## Properties

### damagePerSecond

> `readonly` **damagePerSecond**: `number`

Defined in: [src/equipment/weapons.ts:211](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/equipment/weapons.ts#L211)

Damage per second while firing, reloads ignored.

***

### damagePerShot

> `readonly` **damagePerShot**: `number`

Defined in: [src/equipment/weapons.ts:203](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/equipment/weapons.ts#L203)

Damage of one trigger pull — every projectile of every round in it.

***

### headshotDamagePerShot

> `readonly` **headshotDamagePerShot**: `number`

Defined in: [src/equipment/weapons.ts:205](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/equipment/weapons.ts#L205)

[PersonalWeaponMetrics.damagePerShot](#damagepershot) with every projectile hitting the head.

***

### rateOfFire

> `readonly` **rateOfFire**: `number`

Defined in: [src/equipment/weapons.ts:207](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/equipment/weapons.ts#L207)

Trigger pulls per second.

***

### sustainedDamagePerSecond

> `readonly` **sustainedDamagePerSecond**: `number`

Defined in: [src/equipment/weapons.ts:213](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/equipment/weapons.ts#L213)

Damage per second averaged over reloads — the figure a long fight sees.

***

### sustainedRateOfFire

> `readonly` **sustainedRateOfFire**: `number`

Defined in: [src/equipment/weapons.ts:209](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/equipment/weapons.ts#L209)

Trigger pulls per second averaged over reloads.
