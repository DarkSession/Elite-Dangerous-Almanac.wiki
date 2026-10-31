[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateFuelCapacity

# Function: calculateFuelCapacity()

> **calculateFuelCapacity**(`reserveFuelCapacity`, `modules`): [`FuelCapacity`](../wiki/ships.Interface.FuelCapacity)

Defined in: [src/ships/loadout-calculations.ts:138](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/loadout-calculations.ts#L138)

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
