[EliteDangerousAlmanac](../wiki/DotNet.API) / [Materials](../wiki/DotNet.Materials) / Material

# Record: Material

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/Material.cs:23](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/dotnet/src/EliteDangerousAlmanac/Materials/Material.cs#L23)

One engineering material and how it is classified.

## Remarks

A material is an immutable value: two materials with the same fields compare equal. The category comes from the catalogue the record lives in. There is no separate rarity field — the grade is the rarity.

## Constructors

### new Material()

> **new Material**(`Category`, `Symbol`, `Name`, `ElementSymbol`, `Grade`, `Line`)

#### Parameters

##### Category

[`MaterialCategory`](../wiki/DotNet.Materials.Enumeration.MaterialCategory)

Which category this material belongs to.

##### Symbol

`string`

Frontier's internal symbol, such as `GridResistors` — the id the player journal reports, matched without regard to case. This is the same field, with the same meaning, as the symbol on a ship or outfitting module.

##### Name

`string`

Display name, such as `Grid Resistors`.

##### ElementSymbol

`string?`

The chemical element symbol for a raw material, such as `Fe` for iron. Only raw materials, which are chemical elements, have one; a manufactured or encoded material has `null`.

##### Grade

[`MaterialGrade`](../wiki/DotNet.Materials.Enumeration.MaterialGrade)

The material grade, 1 to 5. Raw materials only reach 4.

##### Line

[`MaterialLine`](../wiki/DotNet.Materials.Enumeration.MaterialLine)

The in-game line (group) this material sits in.

## Properties

### Category

> **Category**: [`MaterialCategory`](../wiki/DotNet.Materials.Enumeration.MaterialCategory)

Which category this material belongs to.

### ElementSymbol

> **ElementSymbol**: `string?`

The chemical element symbol for a raw material, such as `Fe` for iron. Only raw materials, which are chemical elements, have one; a manufactured or encoded material has `null`.

### Grade

> **Grade**: [`MaterialGrade`](../wiki/DotNet.Materials.Enumeration.MaterialGrade)

The material grade, 1 to 5. Raw materials only reach 4.

### Line

> **Line**: [`MaterialLine`](../wiki/DotNet.Materials.Enumeration.MaterialLine)

The in-game line (group) this material sits in.

### Name

> **Name**: `string`

Display name, such as `Grid Resistors`.

### Symbol

> **Symbol**: `string`

Frontier's internal symbol, such as `GridResistors` — the id the player journal reports, matched without regard to case. This is the same field, with the same meaning, as the symbol on a ship or outfitting module.
