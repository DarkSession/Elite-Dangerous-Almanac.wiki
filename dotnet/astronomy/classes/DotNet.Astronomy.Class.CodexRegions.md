[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / CodexRegions

# Class: CodexRegions

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegion.cs:60](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegion.cs#L60)

The 42 codex regions the galaxy is divided into.

## Remarks

Every system belongs to exactly one of them. This class reads what one region is, which costs the region facts alone. [`CodexRegionMap`](../wiki/DotNet.Astronomy.Class.CodexRegionMap) reads which region one place belongs to, which costs the grid the map is drawn on.

A region number of zero means outside the mapped grid, and no region carries it.

The numbers and the names come from the EliteDangerousRegionMap project. See `ATTRIBUTIONS.md` for credit and licence terms.

## Properties

### All

> `static` **All**: `IReadOnlyList<`[`CodexRegion`](../wiki/DotNet.Astronomy.Record.CodexRegion)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegion.cs:71](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegion.cs#L71)

Every codex region, in the order of their numbers.

## Methods

### Find()

> `static` **Find**(`id`): [`CodexRegion`](../wiki/DotNet.Astronomy.Record.CodexRegion)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegion.cs:79](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegion.cs#L79)

Finds a region by its number.

#### Parameters

##### id

`int`

The region number, one through 42.

#### Returns

[`CodexRegion`](../wiki/DotNet.Astronomy.Record.CodexRegion)`?`

The region, or `null` for zero, which means outside the mapped grid, and for any other number no region carries.

### FindByName()

> `static` **FindByName**(`name`): [`CodexRegion`](../wiki/DotNet.Astronomy.Record.CodexRegion)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegion.cs:85](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegion.cs#L85)

Finds a region by its name.

#### Parameters

##### name

`string?`

The region name, in any casing, with any surrounding whitespace.

#### Returns

[`CodexRegion`](../wiki/DotNet.Astronomy.Record.CodexRegion)`?`

The region, or `null` for a name no region carries.
