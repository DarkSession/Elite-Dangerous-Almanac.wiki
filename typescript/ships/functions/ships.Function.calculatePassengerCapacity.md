[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculatePassengerCapacity

# Function: calculatePassengerCapacity()

> **calculatePassengerCapacity**(`modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:125](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/988a6011347c49cb89a0a42ffe9d9db1ef457adc/typescript/src/ships/loadout-calculations.ts#L125)

Sum fitted passenger cabins.

## Parameters

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

`number`

Passenger capacity, in berths. A build with no cabin carries `0`.
