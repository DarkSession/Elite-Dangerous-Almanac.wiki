[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ThrusterCurveParams

# Interface: ThrusterCurveParams

Defined in: [src/ships/mobility.ts:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/mobility.ts#L25)

One post-engineering thruster performance curve.

Masses must be strictly ordered `minMass < optMass < maxMass`. The all-equal
mass form is accepted only for a constant curve. Multipliers must be strictly
ordered `minMultiplier < optMultiplier < maxMultiplier`, or all equal for a
constant curve.

## Extended by

- [`ThrusterParams`](../wiki/ships.Interface.ThrusterParams)

## Properties

### maxMass

> `readonly` **maxMass**: `number`

Defined in: [src/ships/mobility.ts:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/mobility.ts#L31)

Finite non-negative maximum loaded mass the thrusters can move, in tonnes.

***

### maxMultiplier

> `readonly` **maxMultiplier**: `number`

Defined in: [src/ships/mobility.ts:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/mobility.ts#L37)

Finite non-negative performance multiplier at [minMass](../wiki/ships.Interface.ThrusterParams#minmass).

***

### minMass

> `readonly` **minMass**: `number`

Defined in: [src/ships/mobility.ts:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/mobility.ts#L27)

Finite non-negative loaded mass at which performance reaches [maxMultiplier](../wiki/ships.Interface.ThrusterParams#maxmultiplier), in tonnes.

***

### minMultiplier

> `readonly` **minMultiplier**: `number`

Defined in: [src/ships/mobility.ts:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/mobility.ts#L33)

Finite non-negative performance multiplier at [maxMass](../wiki/ships.Interface.ThrusterParams#maxmass).

***

### optMass

> `readonly` **optMass**: `number`

Defined in: [src/ships/mobility.ts:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/mobility.ts#L29)

Finite non-negative loaded mass at which performance is exactly [optMultiplier](../wiki/ships.Interface.ThrusterParams#optmultiplier), in tonnes.

***

### optMultiplier

> `readonly` **optMultiplier**: `number`

Defined in: [src/ships/mobility.ts:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/mobility.ts#L35)

Finite non-negative performance multiplier at [optMass](../wiki/ships.Interface.ThrusterParams#optmass).
