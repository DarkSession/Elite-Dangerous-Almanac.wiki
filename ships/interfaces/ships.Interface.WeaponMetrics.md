[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / WeaponMetrics

# Interface: WeaponMetrics

Defined in: [src/ships/weapons.ts:158](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L158)

What one weapon does per second, sustained and unsustained.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### continuous

> `readonly` **continuous**: `boolean`

Defined in: [src/ships/weapons.ts:197](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L197)

Whether the weapon fires continuously (a beam or mining laser).

***

### damageByType

> `readonly` **damageByType**: [`DamageSplit`](../wiki/ships.Interface.DamageSplit)

Defined in: [src/ships/weapons.ts:193](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L193)

[damagePerSecond](../wiki/ships.Function.damagePerSecond) split by damage type.

#### Remarks

Uses the split supplied in [WeaponStats](../wiki/ships.Interface.WeaponStats). [BuildMetrics.weaponMetrics](../wiki/ships.Class.BuildMetrics#weaponmetrics)
resolves damage-converting experimental effects, Plasma Conversion blueprints and
a journal's own damage-type modifiers before calling this calculation, so fitted
conversions report their resulting split.

***

### damagePerSecond

> `readonly` **damagePerSecond**: `number`

Defined in: [src/ships/weapons.ts:166](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L166)

Damage per second while firing, reloads ignored.

***

### damagePerShot

> `readonly` **damagePerShot**: `number`

Defined in: [src/ships/weapons.ts:160](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L160)

Damage of one shot — `damage × roundsPerShot`.

***

### energyPerSecond

> `readonly` **energyPerSecond**: `number`

Defined in: [src/ships/weapons.ts:170](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L170)

Weapons-capacitor draw per second, in MW, reloads ignored.

***

### heatPerSecond

> `readonly` **heatPerSecond**: `number`

Defined in: [src/ships/weapons.ts:174](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L174)

Heat per second while firing, reloads ignored.

***

### powerDraw

> `readonly` **powerDraw**: `number`

Defined in: [src/ships/weapons.ts:183](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L183)

Power draw, in megawatts — what the weapon asks of the power plant when deployed.

***

### rateOfFire

> `readonly` **rateOfFire**: `number`

Defined in: [src/ships/weapons.ts:162](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L162)

Shots per second; `1` on a continuous-fire weapon, whose stats are per second.

***

### sustainedDamageByType

> `readonly` **sustainedDamageByType**: [`DamageSplit`](../wiki/ships.Interface.DamageSplit)

Defined in: [src/ships/weapons.ts:195](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L195)

[sustainedDamagePerSecond](../wiki/ships.Function.sustainedDamagePerSecond) split by damage type.

***

### sustainedDamagePerSecond

> `readonly` **sustainedDamagePerSecond**: `number`

Defined in: [src/ships/weapons.ts:168](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L168)

Damage per second averaged over reloads — the figure a long fight sees.

***

### sustainedEnergyPerSecond

> `readonly` **sustainedEnergyPerSecond**: `number`

Defined in: [src/ships/weapons.ts:172](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L172)

Weapons-capacitor draw per second, in MW, averaged over reloads.

***

### sustainedHeatPerSecond

> `readonly` **sustainedHeatPerSecond**: `number`

Defined in: [src/ships/weapons.ts:176](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L176)

Heat per second averaged over reloads.

***

### sustainedRateOfFire

> `readonly` **sustainedRateOfFire**: `number`

Defined in: [src/ships/weapons.ts:164](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L164)

Shots per second averaged over reloads. Equals `rateOfFire` when nothing reloads.

***

### thermalLoad

> `readonly` **thermalLoad**: `number`

Defined in: [src/ships/weapons.ts:181](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L181)

The module's thermal-load stat: per discharge for a discrete weapon, already per
second for a continuous beam or mining laser, in the game's thermal-load units.
