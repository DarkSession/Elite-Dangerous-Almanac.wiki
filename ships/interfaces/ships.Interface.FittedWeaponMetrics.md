[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / FittedWeaponMetrics

# Interface: FittedWeaponMetrics

Defined in: [src/ships/build-metrics.ts:313](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L313)

One fitted weapon and what it does, as [BuildMetrics.weaponMetrics](../wiki/ships.Class.BuildMetrics#weaponmetrics) reports it.

## Properties

### ammunition

> `readonly` **ammunition**: [`AmmunitionCapacity`](../wiki/ships.Interface.AmmunitionCapacity) \| `null`

Defined in: [src/ships/build-metrics.ts:329](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L329)

How many rounds it holds when fully rearmed, post-engineering — `null` for a laser,
which carries none. A capacity, not a rearm state: see
[FittedModule.ammunition](../wiki/ships.Interface.FittedModule#ammunition).

***

### armourPiercing?

> `readonly` `optional` **armourPiercing?**: `number`

Defined in: [src/ships/build-metrics.ts:341](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L341)

Armour-piercing rating, absent when unavailable.

***

### enabled

> `readonly` **enabled**: `boolean`

Defined in: [src/ships/build-metrics.ts:321](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L321)

Whether the weapon is switched on — a disabled weapon is excluded from the totals.

***

### falloffRange?

> `readonly` `optional` **falloffRange?**: `number`

Defined in: [src/ships/build-metrics.ts:333](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L333)

Damage-falloff start in metres, absent when the fitted weapon does not state one.

***

### maximumRange?

> `readonly` `optional` **maximumRange?**: `number`

Defined in: [src/ships/build-metrics.ts:331](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L331)

Maximum effective range in metres, absent when the fitted weapon does not state one.

***

### metrics

> `readonly` **metrics**: [`WeaponMetrics`](../wiki/ships.Interface.WeaponMetrics)

Defined in: [src/ships/build-metrics.ts:323](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L323)

What this weapon does per second, post-engineering.

***

### name

> `readonly` **name**: `string`

Defined in: [src/ships/build-metrics.ts:319](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L319)

The weapon's display name, e.g. `"Multi-Cannon"`.

***

### projectileRange?

> `readonly` `optional` **projectileRange?**: [`ProjectileRangeBoundaries`](../wiki/ships.Interface.ProjectileRangeBoundaries)

Defined in: [src/ships/build-metrics.ts:339](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L339)

Exact projectile boundary metadata, absent when unavailable. These are not
effective distances and remain separate from [maximumRange](#maximumrange) and
[falloffRange](#falloffrange).

***

### slot

> `readonly` **slot**: `string`

Defined in: [src/ships/build-metrics.ts:315](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L315)

The hardpoint's slot key, e.g. `"LargeHardpoint1"`.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/build-metrics.ts:317](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/build-metrics.ts#L317)

The weapon's internal symbol.
