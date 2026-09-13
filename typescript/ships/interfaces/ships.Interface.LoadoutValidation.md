[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutValidation

# Interface: LoadoutValidation

Defined in: [src/ships/loadout-validation.ts:110](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/902a5c03a6268e789d9747e1eadc6bdb76e0aeff/typescript/src/ships/loadout-validation.ts#L110)

Summary returned by [validateLoadout](../wiki/ships.Function.validateLoadout).

## Properties

### complete

> `readonly` **complete**: `boolean`

Defined in: [src/ships/loadout-validation.ts:114](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/902a5c03a6268e789d9747e1eadc6bdb76e0aeff/typescript/src/ships/loadout-validation.ts#L114)

Valid, with armour and every operational core mount filled.

***

### issues

> `readonly` **issues**: readonly [`LoadoutIssue`](../wiki/ships.Interface.LoadoutIssue)[]

Defined in: [src/ships/loadout-validation.ts:116](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/902a5c03a6268e789d9747e1eadc6bdb76e0aeff/typescript/src/ships/loadout-validation.ts#L116)

All validation diagnostics.

***

### valid

> `readonly` **valid**: `boolean`

Defined in: [src/ships/loadout-validation.ts:112](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/902a5c03a6268e789d9747e1eadc6bdb76e0aeff/typescript/src/ships/loadout-validation.ts#L112)

No structurally invalid slots, duplicate keys, or incompatible modules.
