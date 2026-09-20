[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / fuelPerJump

# Function: fuelPerJump()

> **fuelPerJump**(`distance`, `mass`, `fuel`, `fsd`): `number`

Defined in: [src/ships/jump-range.ts:211](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/jump-range.ts#L211)

The fuel a single jump of a given distance costs, in tonnes.

## Parameters

### distance

`number`

The jump distance, in light-years. Distances beyond the
[singleJumpRange](../wiki/ships.Function.singleJumpRange) cost more than the tank holds — the result is capped at
the drive's `maxFuel`.

### mass

`number`

Total ship mass excluding fuel, in tonnes (see
[singleJumpRange](../wiki/ships.Function.singleJumpRange)).

### fuel

`number`

Fuel in the tank, in tonnes — sets the mass moved and caps the burn.

### fsd

[`FrameShiftDriveParams`](../wiki/ships.Interface.FrameShiftDriveParams)

The drive constants.

## Returns

`number`

Fuel used, in tonnes, in `[0, min(fuel, maxFuel)]`.

## Remarks

This is EDSY's model: the cost scales as `(distance / maxRange)^fuelPower` of the
tank's per-jump fuel, where `maxRange` is [singleJumpRange](../wiki/ships.Function.singleJumpRange) for the same
mass and fuel. It round-trips at the maximum jump —
`fuelPerJump(singleJumpRange(m, f), m, f)` returns `min(f, maxFuel)` — and, with no
Guardian FSD Booster, is the exact inverse of [singleJumpRange](../wiki/ships.Function.singleJumpRange) at every
distance. With a booster fitted, the booster's flat `jumpBoost` is treated
proportionally (as EDSY does) rather than subtracted, so interior distances are a
close approximation rather than the exact inverse. It matches the fuel figures
EDSY reports.

## Throws

If a quantity is negative or non-finite, or a required drive
constant is not positive.
