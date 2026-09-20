[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / FittedWeaponMetrics

# Interface: FittedWeaponMetrics

Defined in: [src/ships/build-metrics.ts:314](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L314)

One fitted weapon and what it does, as [BuildMetrics.weaponMetrics](../wiki/ships.Class.BuildMetrics#weaponmetrics) reports it.

## Properties

### ammunition

> `readonly` **ammunition**: [`AmmunitionCapacity`](../wiki/ships.Interface.AmmunitionCapacity) \| `null`

Defined in: [src/ships/build-metrics.ts:330](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L330)

How many rounds it holds when fully rearmed, post-engineering — `null` for a laser,
which carries none. A capacity, not a rearm state: see
[FittedModule.ammunition](../wiki/ships.Interface.FittedModule#ammunition).

***

### armourPiercing?

> `readonly` `optional` **armourPiercing?**: `number`

Defined in: [src/ships/build-metrics.ts:342](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L342)

Armour-piercing rating, absent when unavailable.

***

### enabled

> `readonly` **enabled**: `boolean`

Defined in: [src/ships/build-metrics.ts:322](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L322)

Whether the weapon is switched on — a disabled weapon is excluded from the totals.

***

### falloffRange?

> `readonly` `optional` **falloffRange?**: `number`

Defined in: [src/ships/build-metrics.ts:334](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L334)

Damage-falloff start in metres, absent when the fitted weapon does not state one.

***

### maximumRange?

> `readonly` `optional` **maximumRange?**: `number`

Defined in: [src/ships/build-metrics.ts:332](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L332)

Maximum effective range in metres, absent when the fitted weapon does not state one.

***

### metrics

> `readonly` **metrics**: [`WeaponMetrics`](../wiki/ships.Interface.WeaponMetrics)

Defined in: [src/ships/build-metrics.ts:324](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L324)

What this weapon does per second, post-engineering.

***

### name

> `readonly` **name**: `string`

Defined in: [src/ships/build-metrics.ts:320](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L320)

The weapon's display name, e.g. `"Multi-Cannon"`.

***

### projectileRange?

> `readonly` `optional` **projectileRange?**: [`ProjectileRangeBoundaries`](../wiki/ships.Interface.ProjectileRangeBoundaries)

Defined in: [src/ships/build-metrics.ts:340](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L340)

Exact projectile boundary metadata, absent when unavailable. These are not
effective distances and remain separate from [maximumRange](#maximumrange) and
[falloffRange](#falloffrange).

***

### slot

> `readonly` **slot**: `string`

Defined in: [src/ships/build-metrics.ts:316](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L316)

The hardpoint's slot key, e.g. `"LargeHardpoint1"`.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/build-metrics.ts:318](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/build-metrics.ts#L318)

The weapon's internal symbol.
