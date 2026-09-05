[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateFuelCapacity

# Function: calculateFuelCapacity()

> **calculateFuelCapacity**(`reserveFuelCapacity`, `modules`): [`FuelCapacity`](../wiki/ships.Interface.FuelCapacity)

Defined in: [src/ships/loadout-calculations.ts:138](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/2eb584a5d7277eefab1452d550314f5721db5f55/typescript/src/ships/loadout-calculations.ts#L138)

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
