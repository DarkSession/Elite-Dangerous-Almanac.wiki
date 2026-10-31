[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / formatSystemName

# Function: formatSystemName()

> **formatSystemName**(`parts`): `string`

Defined in: [src/astro/system-name.ts:224](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/astro/system-name.ts#L224)

Format parts back into a system name. N1 (and its hyphen) is omitted when zero,
matching the in-game rendering.

## Parameters

### parts

[`SystemNameParts`](../wiki/astro.Interface.SystemNameParts)

The system-name parts to render.

## Returns

`string`

The system name, e.g. `Synuefe EN-H d11-96`.

## Remarks

Letters and mass code are rendered from their numeric indices, so they always
come out canonically cased. The `regionName`, however, is emitted **as stored** —
`formatSystemName` does not re-case it. Round-tripping a lower-cased name through
[parseSystemName](../wiki/astro.Function.parseSystemName) → `formatSystemName` therefore keeps the region's original
casing (`synuefe EN-H d11-96`); for a fully canonical name use
[canonicalizeSystemName](../wiki/astro.Function.canonicalizeSystemName) or `ProceduralSystem.fromName(...).name`.
