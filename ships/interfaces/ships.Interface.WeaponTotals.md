[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / WeaponTotals

# Interface: WeaponTotals

Defined in: [src/ships/weapons.ts:213](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L213)

The additive firepower totals across several weapons.

## Remarks

Per-shot damage, rate of fire and continuous-fire state belong to one weapon and
therefore do not appear here: adding a beam laser's cadence to a multi-cannon's does
not describe either weapon or the build. Use the individual [WeaponMetrics](../wiki/ships.Interface.WeaponMetrics)
when those figures matter.

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### damageByType

> `readonly` **damageByType**: [`DamageSplit`](../wiki/ships.Interface.DamageSplit)

Defined in: [src/ships/weapons.ts:234](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L234)

[damagePerSecond](../wiki/ships.Function.damagePerSecond) split by damage type.

***

### damagePerSecond

> `readonly` **damagePerSecond**: `number`

Defined in: [src/ships/weapons.ts:215](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L215)

Damage per second while firing, summed across the weapons.

***

### energyPerSecond

> `readonly` **energyPerSecond**: `number`

Defined in: [src/ships/weapons.ts:219](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L219)

Weapons-capacitor draw per second, in MW, summed across the weapons.

***

### heatPerSecond

> `readonly` **heatPerSecond**: `number`

Defined in: [src/ships/weapons.ts:223](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L223)

Heat generated per second while firing, summed across the weapons.

***

### powerDraw

> `readonly` **powerDraw**: `number`

Defined in: [src/ships/weapons.ts:232](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L232)

Deployed power draw, in MW, summed across the weapons.

***

### sustainedDamageByType

> `readonly` **sustainedDamageByType**: [`DamageSplit`](../wiki/ships.Interface.DamageSplit)

Defined in: [src/ships/weapons.ts:236](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L236)

[sustainedDamagePerSecond](../wiki/ships.Function.sustainedDamagePerSecond) split by damage type.

***

### sustainedDamagePerSecond

> `readonly` **sustainedDamagePerSecond**: `number`

Defined in: [src/ships/weapons.ts:217](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L217)

Damage per second averaged over reloads, summed across the weapons.

***

### sustainedEnergyPerSecond

> `readonly` **sustainedEnergyPerSecond**: `number`

Defined in: [src/ships/weapons.ts:221](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L221)

Weapons-capacitor draw per second averaged over reloads, in MW.

***

### sustainedHeatPerSecond

> `readonly` **sustainedHeatPerSecond**: `number`

Defined in: [src/ships/weapons.ts:225](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L225)

Heat generated per second averaged over reloads, summed across the weapons.

***

### thermalLoad

> `readonly` **thermalLoad**: `number`

Defined in: [src/ships/weapons.ts:230](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/weapons.ts#L230)

Sum of the included modules' thermal-load stats: one discharge from each discrete
weapon plus each continuous weapon's already-per-second figure.
