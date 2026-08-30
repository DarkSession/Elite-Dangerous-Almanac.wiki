[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / boxelEdgeLy

# Function: boxelEdgeLy()

> **boxelEdgeLy**(`sizeClass`): `number`

Defined in: [src/astro/mass-code.ts:74](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/astro/mass-code.ts#L74)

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
