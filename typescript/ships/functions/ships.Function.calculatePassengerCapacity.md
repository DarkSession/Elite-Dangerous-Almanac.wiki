[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculatePassengerCapacity

# Function: calculatePassengerCapacity()

> **calculatePassengerCapacity**(`modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:125](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/ships/loadout-calculations.ts#L125)

Sum fitted passenger cabins.

## Parameters

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

`number`

Passenger capacity, in berths. A build with no cabin carries `0`.
