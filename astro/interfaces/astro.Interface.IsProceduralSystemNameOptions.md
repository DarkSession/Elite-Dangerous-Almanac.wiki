[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / IsProceduralSystemNameOptions

# Interface: IsProceduralSystemNameOptions

Defined in: [src/astro/system-name.ts:260](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/astro/system-name.ts#L260)

Options for [isProceduralSystemName](../wiki/astro.Function.isProceduralSystemName).

## Properties

### strict?

> `readonly` `optional` **strict?**: `boolean`

Defined in: [src/astro/system-name.ts:266](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/astro/system-name.ts#L266)

When `true`, also require the region to parse as a procedural sector, so
hand-authored region names (e.g. `Pleiades Sector HR-W d1-79`) are rejected.
Defaults to `false`.
