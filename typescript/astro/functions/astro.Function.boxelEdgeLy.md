[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / boxelEdgeLy

# Function: boxelEdgeLy()

> **boxelEdgeLy**(`sizeClass`): `number`

Defined in: [src/astro/mass-code.ts:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/astro/mass-code.ts#L74)

Edge length, in light-years, of a boxel of the given size class.

## Parameters

### sizeClass

`number`

An integer 0–7 (mass codes `a`–`h`).

## Returns

`number`

The boxel edge length in light-years (10, 20, … 1280).

## Throws

If `sizeClass` is not an integer from 0 through 7.
