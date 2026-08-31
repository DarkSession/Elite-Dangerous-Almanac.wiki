[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BuildWeaponMetrics

# Interface: BuildWeaponMetrics

Defined in: [src/ships/build-metrics.ts:345](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L345)

A build's firepower: every fitted weapon, and the totals across the enabled ones.

## Properties

### total

> `readonly` **total**: [`WeaponTotals`](../wiki/ships.Interface.WeaponTotals)

Defined in: [src/ships/build-metrics.ts:352](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L352)

The additive totals across the **enabled** weapons.

***

### weapons

> `readonly` **weapons**: readonly [`FittedWeaponMetrics`](../wiki/ships.Interface.FittedWeaponMetrics)[]

Defined in: [src/ships/build-metrics.ts:350](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L350)

Every fitted weapon in hull slot order. Weapons in unknown or unmapped slots
follow the known slots in their original source order.
