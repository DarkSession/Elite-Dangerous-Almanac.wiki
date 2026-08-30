[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateFuelCapacity

# Function: calculateFuelCapacity()

> **calculateFuelCapacity**(`reserveFuelCapacity`, `modules`): [`FuelCapacity`](../wiki/ships.Interface.FuelCapacity)

Defined in: [src/ships/loadout-calculations.ts:124](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/loadout-calculations.ts#L124)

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
