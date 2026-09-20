[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateUnladenMass

# Function: calculateUnladenMass()

> **calculateUnladenMass**(`hullMass`, `modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:98](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/typescript/src/ships/loadout-calculations.ts#L98)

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
