[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / FrameShiftDriveJumpStats

# Interface: FrameShiftDriveJumpStats

Defined in: [src/ships/module-capabilities.ts:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L42)

Complete frame-shift-drive constants required by jump and fuel calculations.

## Properties

### fuelMul

> `readonly` **fuelMul**: `number`

Defined in: [src/ships/module-capabilities.ts:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L48)

Rating-dependent linear fuel constant. Positive.

***

### fuelPower

> `readonly` **fuelPower**: `number`

Defined in: [src/ships/module-capabilities.ts:50](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L50)

Size-dependent fuel exponent. Positive.

***

### maxFuel

> `readonly` **maxFuel**: `number`

Defined in: [src/ships/module-capabilities.ts:46](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L46)

Maximum fuel consumed by one jump, in tonnes. Positive.

***

### optMass

> `readonly` **optMass**: `number`

Defined in: [src/ships/module-capabilities.ts:44](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L44)

Optimised mass, in tonnes. Positive for every catalogued drive.
