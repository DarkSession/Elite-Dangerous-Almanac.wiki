[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / canonicalizeSectorName

# Function: canonicalizeSectorName()

> **canonicalizeSectorName**(`name`): `string` \| `null`

Defined in: [src/astro/sector-name.ts:949](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/typescript/src/astro/sector-name.ts#L949)

Re-derive a sector name's canonical casing by round-tripping it through the
grid, e.g. `blae eock` → `Blae Eock`. Returns `null` for non-procedural names.

## Parameters

### name

`string`

A procedural sector name in any casing, with optional surrounding
whitespace. A nullish one answers `null`,
matching [sectorGridPositionFromName](../wiki/astro.Function.sectorGridPositionFromName).

## Returns

`string` \| `null`

## Throws

If `name` is present and not a string.
