[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / canonicalizeSectorName

# Function: canonicalizeSectorName()

> **canonicalizeSectorName**(`name`): `string` \| `null`

Defined in: [src/astro/sector-name.ts:949](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/astro/sector-name.ts#L949)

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
