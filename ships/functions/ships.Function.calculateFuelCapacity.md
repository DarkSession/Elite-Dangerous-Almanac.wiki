[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateFuelCapacity

# Function: calculateFuelCapacity()

> **calculateFuelCapacity**(`reserveFuelCapacity`, `modules`): [`FuelCapacity`](../wiki/ships.Interface.FuelCapacity)

Defined in: [src/ships/loadout-calculations.ts:124](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/ships/loadout-calculations.ts#L124)

Sum fitted fuel tanks and the hull reserve.

## Parameters

### reserveFuelCapacity

`number`

Hull reserve in tonnes.

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

[`FuelCapacity`](../wiki/ships.Interface.FuelCapacity)

Main and reserve capacity, in tonnes. No fitted tank is a main of `0`.
