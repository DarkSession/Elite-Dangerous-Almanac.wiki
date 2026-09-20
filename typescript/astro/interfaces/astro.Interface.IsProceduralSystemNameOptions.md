[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / IsProceduralSystemNameOptions

# Interface: IsProceduralSystemNameOptions

Defined in: [src/astro/system-name.ts:260](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/system-name.ts#L260)

Options for [isProceduralSystemName](../wiki/astro.Function.isProceduralSystemName).

## Properties

### strict?

> `readonly` `optional` **strict?**: `boolean`

Defined in: [src/astro/system-name.ts:266](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/system-name.ts#L266)

When `true`, also require the region to parse as a procedural sector, so
hand-authored region names (e.g. `Pleiades Sector HR-W d1-79`) are rejected.
Defaults to `false`.
