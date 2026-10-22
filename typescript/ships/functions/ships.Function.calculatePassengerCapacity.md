[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculatePassengerCapacity

# Function: calculatePassengerCapacity()

> **calculatePassengerCapacity**(`modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:125](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/loadout-calculations.ts#L125)

Sum fitted passenger cabins.

## Parameters

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

`number`

Passenger capacity, in berths. A build with no cabin carries `0`.
