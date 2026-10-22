[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / LoadoutCalculationModule

# Interface: LoadoutCalculationModule

Defined in: [src/ships/loadout-calculations.ts:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/loadout-calculations.ts#L72)

One fitted module reduced to the contributions aggregate calculations need.

## Properties

### cabinCapacity?

> `readonly` `optional` **cabinCapacity?**: `number`

Defined in: [src/ships/loadout-calculations.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/loadout-calculations.ts#L78)

Berths; `undefined` for anything but a passenger cabin.

***

### cargoCapacity?

> `readonly` `optional` **cargoCapacity?**: `number`

Defined in: [src/ships/loadout-calculations.ts:76](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/loadout-calculations.ts#L76)

Cargo tonnes; `undefined` for anything but a cargo rack.

***

### fuelCapacity?

> `readonly` `optional` **fuelCapacity?**: `number`

Defined in: [src/ships/loadout-calculations.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/loadout-calculations.ts#L80)

Fuel tonnes; `undefined` for anything but a fuel tank.

***

### mass

> `readonly` **mass**: `number`

Defined in: [src/ships/loadout-calculations.ts:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/loadout-calculations.ts#L74)

Post-engineering mass in tonnes.
