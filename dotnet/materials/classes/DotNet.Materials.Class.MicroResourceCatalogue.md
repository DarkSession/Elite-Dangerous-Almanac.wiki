[EliteDangerousAlmanac](../wiki/DotNet.API) / [Materials](../wiki/DotNet.Materials) / MicroResourceCatalogue

# Class: MicroResourceCatalogue

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:28](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L28)

The Odyssey micro-resource catalogues and the lookups that search them.

## Remarks

Elite Dangerous: Odyssey adds the on-foot micro resources — the components, data, consumables and items a Commander carries on foot. They are distinct from the ship-side engineering materials, which carry a grade and a line.

Every lookup searches [`All`](../wiki/DotNet.Materials.Class.MicroResourceCatalogue#all) by default, and the by-key lookups take an optional subset. Passing [`All`](../wiki/DotNet.Materials.Class.MicroResourceCatalogue#all), or omitting the argument, answers from an index; every other list is scanned.

The data originates from EDCD FDevIDs, in-game verification and INARA. See `data/materials/SOURCES.md` for provenance and `ATTRIBUTIONS.md` for credit.

## Properties

### All

> `static` **All**: `IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:65](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L65)

Every micro resource: components, then consumables, then data, then items.

### Components

> `static` **Components**: `IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L51)

The manufactured parts spent upgrading suits and hand weapons.

### Consumables

> `static` **Consumables**: `IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L54)

The deployable field tools.

### Data

> `static` **Data**: `IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L57)

The intel and files downloaded, stolen or traded on foot.

### Items

> `static` **Items**: `IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L60)

The physical goods collected and traded on foot.

## Methods

### FindByName()

> `static` **FindByName**(`name`, `microResources?`): [`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:91](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L91)

Finds a micro resource by its display name.

#### Parameters

##### name

`string?`

The display name, such as `Circuit Board`. Leading and trailing whitespace and case are ignored.

##### microResources

`IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>?` = `null`

The subset to search. Omit it to search every micro resource.

#### Returns

[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`?`

The micro resource, or `null` when none has that name.

### FindBySymbol()

> `static` **FindBySymbol**(`symbol`, `microResources?`): [`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L79)

Finds a micro resource by its Frontier symbol, the id the player journal reports.

#### Parameters

##### symbol

`string?`

The internal symbol, such as `graphene`. Leading and trailing whitespace and case are ignored.

##### microResources

`IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>?` = `null`

The subset to search. Omit it to search every micro resource, which is also the only indexed path.

#### Returns

[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`?`

The micro resource, or `null` when none has that symbol.

### InCategory()

> `static` **InCategory**(`category`): `IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:99](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L99)

Every micro resource in one category, in catalogue order.

#### Parameters

##### category

[`MicroResourceCategory`](../wiki/DotNet.Materials.Enumeration.MicroResourceCategory)

The category to match.

#### Returns

`IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>`

The category's own catalogue.

### InCategory()

> `static` **InCategory**(`category`): `IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs:112](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Materials/MicroResourceCatalogue.cs#L112)

Every micro resource in one category, named as the data files spell it.

#### Parameters

##### category

`string?`

The category name.

#### Returns

`IReadOnlyList<`[`MicroResource`](../wiki/DotNet.Materials.Record.MicroResource)`>`

The matches, or an empty list when no category has that name.

#### Remarks

Leading and trailing whitespace and case are ignored.
