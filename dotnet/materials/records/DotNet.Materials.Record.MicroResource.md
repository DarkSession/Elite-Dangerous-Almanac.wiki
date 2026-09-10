[EliteDangerousAlmanac](../wiki/DotNet.API) / [Materials](../wiki/DotNet.Materials) / MicroResource

# Record: MicroResource

Defined in: [dotnet/src/EliteDangerousAlmanac/Materials/MicroResource.cs:45](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/dotnet/src/EliteDangerousAlmanac/Materials/MicroResource.cs#L45)

One Odyssey micro resource in Frontier's registry.

## Remarks

A pure registry record: it says what a micro resource is, not where it is found or what it is worth. Unlike a ship-side [`Material`](../wiki/DotNet.Materials.Record.Material), a micro resource has no grade and no line.

## Constructors

### new MicroResource()

> **new MicroResource**(`Symbol`, `Category`, `Name`)

#### Parameters

##### Symbol

`string`

Frontier's internal symbol, such as `graphene` — the id the player journal reports, matched without regard to case.

##### Category

[`MicroResourceCategory`](../wiki/DotNet.Materials.Enumeration.MicroResourceCategory)

Which on-foot inventory the micro resource belongs to.

##### Name

`string`

Display name, such as `Graphene`.

## Properties

### Category

> **Category**: [`MicroResourceCategory`](../wiki/DotNet.Materials.Enumeration.MicroResourceCategory)

Which on-foot inventory the micro resource belongs to.

### Name

> **Name**: `string`

Display name, such as `Graphene`.

### Symbol

> **Symbol**: `string`

Frontier's internal symbol, such as `graphene` — the id the player journal reports, matched without regard to case.
