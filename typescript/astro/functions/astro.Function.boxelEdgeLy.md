[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / boxelEdgeLy

# Function: boxelEdgeLy()

> **boxelEdgeLy**(`sizeClass`): `number`

Defined in: [src/astro/mass-code.ts:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/astro/mass-code.ts#L74)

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
