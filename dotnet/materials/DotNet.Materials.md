[EliteDangerousAlmanac](../wiki/DotNet.API) / Materials

# Materials

The two things a commander collects and spends: ship engineering materials, and the
Odyssey micro resources on-foot engineering asks for.

[MaterialCatalogue](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Materials.Class.MaterialCatalogue)
holds the raw, manufactured and encoded materials, each a
[Material](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Materials.Record.Material)
carrying its category, its line and its
[MaterialGrade](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Materials.Enumeration.MaterialGrade)
— which is the material's rarity, so there is no separate rarity field to keep in step.

[MicroResourceCatalogue](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Materials.Class.MicroResourceCatalogue)
holds the components, data, items and consumables, each a
[MicroResource](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Materials.Record.MicroResource).

Both catalogues take a name or a symbol in any casing, with any surrounding whitespace,
and answer `null` for one no record carries.

## Classes

- [MaterialCatalogue](../wiki/DotNet.Materials.Class.MaterialCatalogue)
- [MaterialCategories](../wiki/DotNet.Materials.Class.MaterialCategories)
- [MaterialLines](../wiki/DotNet.Materials.Class.MaterialLines)
- [MicroResourceCatalogue](../wiki/DotNet.Materials.Class.MicroResourceCatalogue)
- [MicroResourceCategories](../wiki/DotNet.Materials.Class.MicroResourceCategories)

## Records

- [Material](../wiki/DotNet.Materials.Record.Material)
- [MicroResource](../wiki/DotNet.Materials.Record.MicroResource)

## Enumerations

- [MaterialCategory](../wiki/DotNet.Materials.Enumeration.MaterialCategory)
- [MaterialGrade](../wiki/DotNet.Materials.Enumeration.MaterialGrade)
- [MaterialLine](../wiki/DotNet.Materials.Enumeration.MaterialLine)
- [MicroResourceCategory](../wiki/DotNet.Materials.Enumeration.MicroResourceCategory)
