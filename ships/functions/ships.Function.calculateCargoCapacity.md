[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / calculateCargoCapacity

# Function: calculateCargoCapacity()

> **calculateCargoCapacity**(`modules`): `number`

Defined in: [src/ships/loadout-calculations.ts:113](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/loadout-calculations.ts#L113)

Sum fitted cargo racks.

## Parameters

### modules

readonly [`LoadoutCalculationModule`](../wiki/ships.Interface.LoadoutCalculationModule)[]

Resolved fitted-module contributions.

## Returns

`number`

Cargo capacity in tonnes. A build with no rack carries `0`.
