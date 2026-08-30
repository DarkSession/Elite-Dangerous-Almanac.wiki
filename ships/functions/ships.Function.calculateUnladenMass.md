[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateUnladenMass

# Function: calculateUnladenMass()

> **calculateUnladenMass**(`hullMass`, `modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:96](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/ships/loadout-calculations.ts#L96)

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
