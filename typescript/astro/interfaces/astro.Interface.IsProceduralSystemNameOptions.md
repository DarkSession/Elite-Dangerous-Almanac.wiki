[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / IsProceduralSystemNameOptions

# Interface: IsProceduralSystemNameOptions

Defined in: [src/astro/system-name.ts:260](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/astro/system-name.ts#L260)

Options for [isProceduralSystemName](../wiki/astro.Function.isProceduralSystemName).

## Properties

### strict?

> `readonly` `optional` **strict?**: `boolean`

Defined in: [src/astro/system-name.ts:266](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/astro/system-name.ts#L266)

When `true`, also require the region to parse as a procedural sector, so
hand-authored region names (e.g. `Pleiades Sector HR-W d1-79`) are rejected.
Defaults to `false`.
