[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / HeatWeapon

# Interface: HeatWeapon

Defined in: [src/ships/heat.ts:90](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/heat.ts#L90)

One enabled weapon's contribution to a build's heat.

## Properties

### distributorDraw?

> `readonly` `optional` **distributorDraw?**: `number`

Defined in: [src/ships/heat.ts:106](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/heat.ts#L106)

Weapons-capacitor draw of one discharge, in megajoules
([OutfittingModule.distributorDraw](../wiki/ships.Interface.OutfittingModule#distributordraw)). Defaults to `0`.

#### Remarks

Read together with [HeatInput.weaponsCapacity](../wiki/ships.Interface.HeatInput#weaponscapacity) to work out how much the
capacitor's state amplifies the weapon's heat: a shot the capacitor cannot cover
generates up to five times its thermal load.

***

### heatPerSecond?

> `readonly` `optional` **heatPerSecond?**: `number`

Defined in: [src/ships/heat.ts:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/heat.ts#L96)

Heat per second the weapon generates while firing, in thermal-load units.
[WeaponMetrics.sustainedHeatPerSecond](../wiki/ships.Interface.WeaponMetrics#sustainedheatpersecond) is the figure to pass — it folds in
the reloads a long engagement spends not firing. Defaults to `0`.
