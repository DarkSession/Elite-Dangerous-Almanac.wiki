[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / MassCurveStats

# Interface: MassCurveStats

Defined in: [src/ships/module-capabilities.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L78)

A complete three-point performance curve over hull mass.

## Properties

### maxMass

> `readonly` **maxMass**: `number`

Defined in: [src/ships/module-capabilities.ts:84](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L84)

Maximum curve mass, in tonnes. Positive.

***

### maxMultiplier

> `readonly` **maxMultiplier**: `number`

Defined in: [src/ships/module-capabilities.ts:90](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L90)

Dimensionless maximum performance multiplier, reached at `minMass`. Positive.

***

### minMass

> `readonly` **minMass**: `number`

Defined in: [src/ships/module-capabilities.ts:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L82)

Minimum curve mass, in tonnes. Positive.

***

### minMultiplier

> `readonly` **minMultiplier**: `number`

Defined in: [src/ships/module-capabilities.ts:88](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L88)

Dimensionless minimum performance multiplier, reached at `maxMass`. Positive.

***

### optMass

> `readonly` **optMass**: `number`

Defined in: [src/ships/module-capabilities.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L80)

Optimised hull mass, in tonnes. Positive.

***

### optMultiplier

> `readonly` **optMultiplier**: `number`

Defined in: [src/ships/module-capabilities.ts:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/module-capabilities.ts#L86)

Dimensionless performance multiplier at `optMass`. Positive.
