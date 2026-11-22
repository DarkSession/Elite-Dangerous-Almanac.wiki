[EliteDangerousAlmanac](../wiki/DotNet.API) / [Materials](../wiki/DotNet.Materials) / MicroResourceCategories

# Class: MicroResourceCategories

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResource.cs:22](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Materials/MicroResource.cs#L22)

Reads a [`MicroResourceCategory`](../wiki/DotNet.Materials.Enumeration.MicroResourceCategory) from its name.

## Methods

### TryParse()

> `static` **TryParse**(`name`, `category`): `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResource.cs:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Materials/MicroResource.cs#L29)

Reads a category from its name.

#### Parameters

##### name

`string?`

The category name: `component`, `consumable`, `data` or `item`.

##### category

`out` [`MicroResourceCategory`](../wiki/DotNet.Materials.Enumeration.MicroResourceCategory)

The category the name denotes, when the answer is `true`.

#### Returns

`bool`

`true` when the name denotes a category.

#### Remarks

Leading and trailing whitespace and case are ignored.
