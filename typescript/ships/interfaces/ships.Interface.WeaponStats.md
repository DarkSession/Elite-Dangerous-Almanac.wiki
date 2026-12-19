[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / WeaponStats

# Interface: WeaponStats

Defined in: [src/ships/weapons.ts:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L57)

The weapon stats a DPS calculation needs — all post-engineering.

## Remarks

An [OutfittingModule](../wiki/ships.Interface.OutfittingModule) record satisfies this as-is, so you can pass a catalogue
entry straight in. Every field is optional: a weapon carries only the ones that
apply to it. Fields used directly by these calculations state their omitted
behavior below; informational fields remain absent when unknown or inapplicable.

## Properties

### ammoMaximum?

> `readonly` `optional` **ammoMaximum?**: `number`

Defined in: [src/ships/weapons.ts:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L96)

Reserve rounds behind the clip. Absent means nothing limits them.

#### Remarks

No per-second figure reads it — a reserve says how long a weapon can keep firing,
not how hard. It is carried here so `weaponStatsFor` hands
[ammunitionCapacity](../wiki/ships.Function.ammunitionCapacity) everything it needs from one record.

***

### armourPiercing?

> `readonly` `optional` **armourPiercing?**: `number`

Defined in: [src/ships/weapons.ts:121](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L121)

Armour piercing rating, against a hull's hardness. Absent means the rating is
unknown; callers of [armourPiercingFactor](../wiki/ships.Function.armourPiercingFactor) must supply an explicit value.

***

### burstInterval?

> `readonly` `optional` **burstInterval?**: `number`

Defined in: [src/ships/weapons.ts:76](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L76)

Seconds between shots — between *bursts* on a burst-fire weapon. Only
[combinedRateOfFire](../wiki/ships.Function.combinedRateOfFire) uses it; the per-second figures work off
[WeaponStats.rateOfFire](#rateoffire).

***

### burstRateOfFire?

> `readonly` `optional` **burstRateOfFire?**: `number`

Defined in: [src/ships/weapons.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L80)

Shots per second within a burst. Defaults to `1`.

***

### burstRounds?

> `readonly` `optional` **burstRounds?**: `number`

Defined in: [src/ships/weapons.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L78)

Shots in one burst. Defaults to `1`.

***

### chargeTime?

> `readonly` `optional` **chargeTime?**: `number`

Defined in: [src/ships/weapons.ts:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L85)

Seconds spent charging before a shot (rail guns). Absent means no charge delay is
recorded; these calculations do not fold charge time into `rateOfFire` or DPS.

***

### clipSize?

> `readonly` `optional` **clipSize?**: `number`

Defined in: [src/ships/weapons.ts:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L87)

Rounds in a clip. Absent means the weapon never stops to reload.

***

### damage?

> `readonly` `optional` **damage?**: `number`

Defined in: [src/ships/weapons.ts:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L59)

Damage per round — or per second on a continuous-fire weapon. Defaults to `0`.

***

### damageComponents?

> `readonly` `optional` **damageComponents?**: [`DamageComponents`](../wiki/ships.Interface.DamageComponents)

Defined in: [src/ships/weapons.ts:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L63)

Exact damage amounts. When present, these are authoritative for damage splits.

***

### damageDistribution?

> `readonly` `optional` **damageDistribution?**: [`DamageDistribution`](../wiki/ships.Interface.DamageDistribution)

Defined in: [src/ships/weapons.ts:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L61)

How the damage splits by type. Defaults to all-absolute if absent.

***

### distributorDraw?

> `readonly` `optional` **distributorDraw?**: `number`

Defined in: [src/ships/weapons.ts:100](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L100)

Weapons-capacitor draw per shot (per second when continuous), in MW. Defaults to `0`.

***

### falloffRange?

> `readonly` `optional` **falloffRange?**: `number`

Defined in: [src/ships/weapons.ts:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L111)

Range at which damage begins to drop off, in metres. Absent means full damage
through `maximumRange`, then zero beyond it.

***

### maximumRange?

> `readonly` `optional` **maximumRange?**: `number`

Defined in: [src/ships/weapons.ts:106](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L106)

Maximum range, in metres. Absent means [damageFalloff](../wiki/ships.Function.damageFalloff) imposes no range cap.

***

### powerDraw?

> `readonly` `optional` **powerDraw?**: `number`

Defined in: [src/ships/weapons.ts:104](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L104)

Power draw, in megawatts — echoed through to the metrics. Defaults to `0`.

***

### projectileRange?

> `readonly` `optional` **projectileRange?**: [`ProjectileRangeBoundaries`](../wiki/ships.Interface.ProjectileRangeBoundaries)

Defined in: [src/ships/weapons.ts:116](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L116)

Projectile boundary parameters, which are not effective distances. Absent means
no boundary metadata is known; [damageFalloff](../wiki/ships.Function.damageFalloff) ignores it either way.

***

### rateOfFire?

> `readonly` `optional` **rateOfFire?**: `number`

Defined in: [src/ships/weapons.ts:70](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L70)

Shots per second, burst pattern folded in. Absent marks a **continuous-fire**
weapon, whose per-second stats are used as they stand.

***

### reloadTime?

> `readonly` `optional` **reloadTime?**: `number`

Defined in: [src/ships/weapons.ts:98](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L98)

Seconds to reload a clip. Defaults to `0`.

***

### roundsPerShot?

> `readonly` `optional` **roundsPerShot?**: `number`

Defined in: [src/ships/weapons.ts:65](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L65)

Rounds fired per shot. Defaults to `1`.

***

### thermalLoad?

> `readonly` `optional` **thermalLoad?**: `number`

Defined in: [src/ships/weapons.ts:102](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/ships/weapons.ts#L102)

Heat per shot (per second when continuous). Defaults to `0`.
