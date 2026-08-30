[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutValidation

# Interface: LoadoutValidation

Defined in: [src/ships/loadout-validation.ts:104](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/loadout-validation.ts#L104)

Summary returned by [validateLoadout](../wiki/ships.Function.validateLoadout).

## Properties

### complete

> `readonly` **complete**: `boolean`

Defined in: [src/ships/loadout-validation.ts:108](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/loadout-validation.ts#L108)

Valid, with armour and every operational core mount filled.

***

### issues

> `readonly` **issues**: readonly [`LoadoutIssue`](../wiki/ships.Interface.LoadoutIssue)[]

Defined in: [src/ships/loadout-validation.ts:110](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/loadout-validation.ts#L110)

All validation diagnostics.

***

### valid

> `readonly` **valid**: `boolean`

Defined in: [src/ships/loadout-validation.ts:106](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/loadout-validation.ts#L106)

No structurally invalid slots, duplicate keys, or incompatible modules.
