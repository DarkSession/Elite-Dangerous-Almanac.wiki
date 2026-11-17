[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / isPermitLockedRegionName

# Function: isPermitLockedRegionName()

> **isPermitLockedRegionName**(`name`): `boolean`

Defined in: [src/astro/permit-locked-regions.ts:46](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/astro/permit-locked-regions.ts#L46)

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
