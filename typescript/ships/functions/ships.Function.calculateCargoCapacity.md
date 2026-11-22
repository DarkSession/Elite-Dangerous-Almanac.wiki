[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateCargoCapacity

# Function: calculateCargoCapacity()

> **calculateCargoCapacity**(`modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:113](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/loadout-calculations.ts#L113)

Sum fitted cargo racks.

## Parameters

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

`number`

Cargo capacity in tonnes. A build with no rack carries `0`.
