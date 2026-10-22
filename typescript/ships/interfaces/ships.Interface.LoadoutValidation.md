[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutValidation

# Interface: LoadoutValidation

Defined in: [src/ships/loadout-validation.ts:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/loadout-validation.ts#L111)

Summary returned by [validateLoadout](../wiki/ships.Function.validateLoadout).

## Properties

### complete

> `readonly` **complete**: `boolean`

Defined in: [src/ships/loadout-validation.ts:115](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/loadout-validation.ts#L115)

Valid, with armour and every operational core mount filled.

***

### issues

> `readonly` **issues**: readonly [`LoadoutIssue`](../wiki/ships.Interface.LoadoutIssue)[]

Defined in: [src/ships/loadout-validation.ts:117](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/loadout-validation.ts#L117)

All validation diagnostics.

***

### valid

> `readonly` **valid**: `boolean`

Defined in: [src/ships/loadout-validation.ts:113](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/loadout-validation.ts#L113)

No structurally invalid slots, duplicate keys, or incompatible modules.
