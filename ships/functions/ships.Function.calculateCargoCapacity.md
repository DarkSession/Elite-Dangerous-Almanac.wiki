[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateCargoCapacity

# Function: calculateCargoCapacity()

> **calculateCargoCapacity**(`modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:111](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/loadout-calculations.ts#L111)

Sum fitted cargo racks.

## Parameters

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

`number`

Cargo capacity in tonnes. A build with no rack carries `0`.
