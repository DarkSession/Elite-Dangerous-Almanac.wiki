[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateUnladenMass

# Function: calculateUnladenMass()

> **calculateUnladenMass**(`hullMass`, `modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:98](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/4f6f99f8e5ae83f15583fd3ddd565a8e134c3eec/typescript/src/ships/loadout-calculations.ts#L98)

Sum hull and fitted-module mass, in tonnes.

## Parameters

### hullMass

`number`

Empty-hull mass in tonnes.

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

`number`

Mass in tonnes: `calculateUnladenMass(25, [{ mass: 2 }])` is `27`.
