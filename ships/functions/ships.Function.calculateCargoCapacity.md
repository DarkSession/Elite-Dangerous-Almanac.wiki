[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateCargoCapacity

# Function: calculateCargoCapacity()

> **calculateCargoCapacity**(`modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:113](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/47ba8f92118aec3279675afb875bec1115bd53ca/typescript/src/ships/loadout-calculations.ts#L113)

Sum fitted cargo racks.

## Parameters

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

`number`

Cargo capacity in tonnes. A build with no rack carries `0`.
