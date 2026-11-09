[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / EquipmentGrades

# Class: EquipmentGrades

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/EquipmentGrades.cs:10](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Equipment/EquipmentGrades.cs#L10)

The grade ladder Pioneer Supplies sells a suit and a weapon along.

## Remarks

A grade is a whole number from one through five. The stock article is grade one, and every upgrade step buys the next rung.

## Fields

### Highest

> `const` **Highest**: `int` = `5`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/EquipmentGrades.cs:16](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Equipment/EquipmentGrades.cs#L16)

The grade the last upgrade step reaches.

### Lowest

> `const` **Lowest**: `int` = `1`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/EquipmentGrades.cs:13](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Equipment/EquipmentGrades.cs#L13)

The stock grade every suit and weapon is sold at.

## Methods

### IsGrade()

> `static` **IsGrade**(`grade`): `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/EquipmentGrades.cs:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Equipment/EquipmentGrades.cs#L21)

Answers whether a figure names a grade.

#### Parameters

##### grade

`double`

The figure to judge.

#### Returns

`bool`

`true` for a whole number from one through five.
