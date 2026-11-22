[EliteDangerousAlmanac](../wiki/DotNet.API) / [Materials](../wiki/DotNet.Materials) / MaterialCategories

# Class: MaterialCategories

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MaterialCategory.cs:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Materials/MaterialCategory.cs#L19)

Reads a [`MaterialCategory`](../wiki/DotNet.Materials.Enumeration.MaterialCategory) from its name.

## Methods

### TryParse()

> `static` **TryParse**(`name`, `category`): `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MaterialCategory.cs:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Materials/MaterialCategory.cs#L29)

Reads a category from its name.

#### Parameters

##### name

`string?`

The category name: `raw`, `manufactured` or `encoded`.

##### category

`out` [`MaterialCategory`](../wiki/DotNet.Materials.Enumeration.MaterialCategory)

The category the name denotes, when the answer is `true`.

#### Returns

`bool`

`true` when the name denotes a category.

#### Remarks

Leading and trailing whitespace and case are ignored, so a value that arrived from a saved filter or a dropdown resolves without cleaning it first.
