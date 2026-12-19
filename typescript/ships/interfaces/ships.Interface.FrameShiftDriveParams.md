[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / FrameShiftDriveParams

# Interface: FrameShiftDriveParams

Defined in: [src/ships/jump-range.ts:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/jump-range.ts#L34)

The frame shift drive constants a jump calculation needs — all post-engineering.

## Remarks

`optMass` and `maxFuel` are what engineering changes (Long Range raises `optMass`;
some effects change `maxFuel`); `fuelMul` and `fuelPower` are intrinsic to the
drive and never modified. Read these off the drive's module record from
`./modules-core` (and, for a Guardian FSD Booster's `jumpBoost`,
`./modules-internal`), whose records carry their stats.

## Properties

### fuelMul

> `readonly` **fuelMul**: `number`

Defined in: [src/ships/jump-range.ts:40](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/jump-range.ts#L40)

The drive's finite, positive rating (linear) fuel constant.

***

### fuelPower

> `readonly` **fuelPower**: `number`

Defined in: [src/ships/jump-range.ts:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/jump-range.ts#L42)

The drive's finite, positive size (power) fuel constant.

***

### jumpBoost?

> `readonly` `optional` **jumpBoost?**: `number`

Defined in: [src/ships/jump-range.ts:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/jump-range.ts#L47)

Flat bonus added to every jump, in light-years, from a Guardian FSD Booster.
Finite and non-negative. Defaults to `0` (no booster).

***

### maxFuel

> `readonly` **maxFuel**: `number`

Defined in: [src/ships/jump-range.ts:38](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/jump-range.ts#L38)

Maximum fuel drawn for a single jump, in tonnes — finite and non-negative.

***

### optMass

> `readonly` **optMass**: `number`

Defined in: [src/ships/jump-range.ts:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/jump-range.ts#L36)

Optimised mass, in tonnes — finite and positive.
