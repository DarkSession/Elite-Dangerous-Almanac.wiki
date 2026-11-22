[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateUnladenMass

# Function: calculateUnladenMass()

> **calculateUnladenMass**(`hullMass`, `modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:98](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/loadout-calculations.ts#L98)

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
