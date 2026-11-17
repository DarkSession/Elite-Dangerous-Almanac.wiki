[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / EngineeringMaterial

# Record: EngineeringMaterial

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs#L48)

One material an engineering step consumes.

## Constructors

### new EngineeringMaterial()

> **new EngineeringMaterial**(`Symbol`, `Name`, `Count`)

#### Parameters

##### Symbol

`string`

The material's Frontier symbol, such as `ChemicalManipulators`. It is the key into the material catalogue for the material's own grade and category.

##### Name

`string`

The display name, such as `Chemical Manipulators`.

##### Count

`int`

How many of this material the step consumes.

## Properties

### Count

> **Count**: `int`

How many of this material the step consumes.

### Name

> **Name**: `string`

The display name, such as `Chemical Manipulators`.

### Symbol

> **Symbol**: `string`

The material's Frontier symbol, such as `ChemicalManipulators`. It is the key into the material catalogue for the material's own grade and category.
