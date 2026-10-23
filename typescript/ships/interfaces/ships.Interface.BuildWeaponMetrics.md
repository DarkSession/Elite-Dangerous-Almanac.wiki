[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BuildWeaponMetrics

# Interface: BuildWeaponMetrics

Defined in: [src/ships/build-metrics.ts:346](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/build-metrics.ts#L346)

A build's firepower: every fitted weapon, and the totals across the enabled ones.

## Properties

### total

> `readonly` **total**: [`WeaponTotals`](../wiki/ships.Interface.WeaponTotals)

Defined in: [src/ships/build-metrics.ts:353](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/build-metrics.ts#L353)

The additive totals across the **enabled** weapons.

***

### weapons

> `readonly` **weapons**: readonly [`FittedWeaponMetrics`](../wiki/ships.Interface.FittedWeaponMetrics)[]

Defined in: [src/ships/build-metrics.ts:351](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/build-metrics.ts#L351)

Every fitted weapon in hull slot order. Weapons in unknown or unmapped slots
follow the known slots in their original source order.
