[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / isPermitLockedRegionName

# Function: isPermitLockedRegionName()

> **isPermitLockedRegionName**(`name`): `boolean`

Defined in: [src/astro/permit-locked-regions.ts:46](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/astro/permit-locked-regions.ts#L46)

Whether a region is permit-locked, by its exact name.

## Parameters

### name

`string`

A hand-authored region name in any casing, with optional
surrounding whitespace.

## Returns

`boolean`

`true` when the exact region is permit-locked. A system name inside the
region does not count as an exact region-name match.

## Throws

If `name` is present and not a string. A nullish
`name` is a miss, answered the way an unrecognised one is.
