[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / isPermitLockedRegionName

# Function: isPermitLockedRegionName()

> **isPermitLockedRegionName**(`name`): `boolean`

Defined in: [src/astro/permit-locked-regions.ts:46](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/astro/permit-locked-regions.ts#L46)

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
