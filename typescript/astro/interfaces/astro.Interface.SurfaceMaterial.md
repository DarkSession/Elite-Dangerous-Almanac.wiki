[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / SurfaceMaterial

# Interface: SurfaceMaterial

Defined in: [src/astro/body-scan.ts:94](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/astro/body-scan.ts#L94)

One material available at a landable body's surface, as one entry of
[BodyProperties.Materials](../wiki/astro.Interface.BodyProperties#materials).

## Remarks

`Name` is the journal's material symbol in lower case, which is what
`getMaterialBySymbol` (`../materials`) takes — the same spelling a `MaterialCollected`
line uses.

## Properties

### Name

> `readonly` **Name**: `string`

Defined in: [src/astro/body-scan.ts:96](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/astro/body-scan.ts#L96)

The material's journal symbol, lower-cased, e.g. `"iron"`, `"sulphur"`.

***

### Name\_Localised?

> `readonly` `optional` **Name\_Localised?**: `string`

Defined in: [src/astro/body-scan.ts:98](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/astro/body-scan.ts#L98)

The material's display name, when the game localised it into the line.

***

### Percent

> `readonly` **Percent**: `number`

Defined in: [src/astro/body-scan.ts:100](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/astro/body-scan.ts#L100)

Share of the body's surface materials, as a **percentage** out of 100.
