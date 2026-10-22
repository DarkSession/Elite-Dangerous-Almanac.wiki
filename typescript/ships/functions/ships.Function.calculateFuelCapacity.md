[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateFuelCapacity

# Function: calculateFuelCapacity()

> **calculateFuelCapacity**(`reserveFuelCapacity`, `modules`): [`FuelCapacity`](../wiki/ships.Interface.FuelCapacity)

Defined in: [src/ships/loadout-calculations.ts:138](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/loadout-calculations.ts#L138)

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
