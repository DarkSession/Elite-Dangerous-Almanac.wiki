[EliteDangerousAlmanac](../wiki/DotNet.API) / [Materials](../wiki/DotNet.Materials) / MaterialGrade

# Enumeration: MaterialGrade

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs:12](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs#L12)

A material grade, 1 to 5. A material's grade is its rarity: each member is named for the rarity the grade denotes, so a material carries no separate rarity field.

## Remarks

Raw materials only reach [`Rare`](../wiki/DotNet.Materials.Enumeration.MaterialGrade#rare); grade 5 appears in the manufactured and encoded categories only. The numeric values match Frontier's own grading, so a grade compares equal to the plain number.

## Enumeration Members

### VeryCommon

> **VeryCommon** = `1`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs:15](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs#L15)

Grade 1 — very common.

### Common

> **Common** = `2`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs:18](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs#L18)

Grade 2 — common.

### Standard

> **Standard** = `3`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs#L21)

Grade 3 — standard.

### Rare

> **Rare** = `4`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs:24](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs#L24)

Grade 4 — rare. The highest grade a raw element reaches.

### VeryRare

> **VeryRare** = `5`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Materials/MaterialGrade.cs#L27)

Grade 5 — very rare. Manufactured and encoded materials only.
