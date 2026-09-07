[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / formatSystemName

# Function: formatSystemName()

> **formatSystemName**(`parts`): `string`

Defined in: [src/astro/system-name.ts:224](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/astro/system-name.ts#L224)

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
