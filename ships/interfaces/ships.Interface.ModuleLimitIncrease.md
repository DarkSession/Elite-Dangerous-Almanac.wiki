[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleLimitIncrease

# Interface: ModuleLimitIncrease

Defined in: [src/ships/modules.ts:129](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/modules.ts#L129)

A fitted module's increase to one [ModuleLimitGroup](../wiki/ships.TypeAlias.ModuleLimitGroup) allowance.

## Properties

### amount

> `readonly` **amount**: `number`

Defined in: [src/ships/modules.ts:133](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/modules.ts#L133)

Additional modules allowed, as a positive whole-module count (`1` or greater).

***

### group

> `readonly` **group**: `"experimentalWeapon"`

Defined in: [src/ships/modules.ts:131](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/modules.ts#L131)

Limit family whose allowance is increased.
