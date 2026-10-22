[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / WeaponMetrics

# Interface: WeaponMetrics

Defined in: [src/ships/weapons.ts:161](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L161)

What one weapon does per second, sustained and unsustained.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### continuous

> `readonly` **continuous**: `boolean`

Defined in: [src/ships/weapons.ts:200](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L200)

Whether the weapon fires continuously (a beam or mining laser).

***

### damageByType

> `readonly` **damageByType**: [`DamageSplit`](../wiki/ships.Interface.DamageSplit)

Defined in: [src/ships/weapons.ts:196](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L196)

[damagePerSecond](../wiki/ships.Function.damagePerSecond) split by damage type.

#### Remarks

Uses the split supplied in [WeaponStats](../wiki/ships.Interface.WeaponStats). [BuildMetrics.weaponMetrics](../wiki/ships.Class.BuildMetrics#weaponmetrics)
resolves damage-converting experimental effects, Plasma Conversion blueprints and
a journal's own damage-type modifiers before calling this calculation, so fitted
conversions report their resulting split.

***

### damagePerSecond

> `readonly` **damagePerSecond**: `number`

Defined in: [src/ships/weapons.ts:169](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L169)

Damage per second while firing, reloads ignored.

***

### damagePerShot

> `readonly` **damagePerShot**: `number`

Defined in: [src/ships/weapons.ts:163](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L163)

Damage of one shot — `damage × roundsPerShot`.

***

### energyPerSecond

> `readonly` **energyPerSecond**: `number`

Defined in: [src/ships/weapons.ts:173](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L173)

Weapons-capacitor draw per second, in MW, reloads ignored.

***

### heatPerSecond

> `readonly` **heatPerSecond**: `number`

Defined in: [src/ships/weapons.ts:177](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L177)

Heat per second while firing, reloads ignored.

***

### powerDraw

> `readonly` **powerDraw**: `number`

Defined in: [src/ships/weapons.ts:186](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L186)

Power draw, in megawatts — what the weapon asks of the power plant when deployed.

***

### rateOfFire

> `readonly` **rateOfFire**: `number`

Defined in: [src/ships/weapons.ts:165](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L165)

Shots per second; `1` on a continuous-fire weapon, whose stats are per second.

***

### sustainedDamageByType

> `readonly` **sustainedDamageByType**: [`DamageSplit`](../wiki/ships.Interface.DamageSplit)

Defined in: [src/ships/weapons.ts:198](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L198)

[sustainedDamagePerSecond](../wiki/ships.Function.sustainedDamagePerSecond) split by damage type.

***

### sustainedDamagePerSecond

> `readonly` **sustainedDamagePerSecond**: `number`

Defined in: [src/ships/weapons.ts:171](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L171)

Damage per second averaged over reloads — the figure a long fight sees.

***

### sustainedEnergyPerSecond

> `readonly` **sustainedEnergyPerSecond**: `number`

Defined in: [src/ships/weapons.ts:175](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L175)

Weapons-capacitor draw per second, in MW, averaged over reloads.

***

### sustainedHeatPerSecond

> `readonly` **sustainedHeatPerSecond**: `number`

Defined in: [src/ships/weapons.ts:179](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L179)

Heat per second averaged over reloads.

***

### sustainedRateOfFire

> `readonly` **sustainedRateOfFire**: `number`

Defined in: [src/ships/weapons.ts:167](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L167)

Shots per second averaged over reloads. Equals `rateOfFire` when nothing reloads.

***

### thermalLoad

> `readonly` **thermalLoad**: `number`

Defined in: [src/ships/weapons.ts:184](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/weapons.ts#L184)

The module's thermal-load stat: per discharge for a discrete weapon, already per
second for a continuous beam or mining laser, in the game's thermal-load units.
