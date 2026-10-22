[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateCargoCapacity

# Function: calculateCargoCapacity()

> **calculateCargoCapacity**(`modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:113](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/loadout-calculations.ts#L113)

Sum fitted cargo racks.

## Parameters

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

`number`

Cargo capacity in tonnes. A build with no rack carries `0`.
