[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / BoxelCodexRegion

# Record: BoxelCodexRegion

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegionMap.cs:15](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/dotnet/src/EliteDangerousAlmanac/Astronomy/CodexRegionMap.cs#L15)

The corner of a system's boxel, and the codex region there.

## Constructors

### new BoxelCodexRegion()

> **new BoxelCodexRegion**(`X`, `Y`, `Z`, `Region`)

#### Parameters

##### X

`double`

The corner's galactic X in light years, with Sol at the origin.

##### Y

`double`

The corner's galactic Y in light years.

##### Z

`double`

The corner's galactic Z in light years.

##### Region

[`CodexRegion`](../wiki/DotNet.Astronomy.Record.CodexRegion)`?`

The region at the corner, or `null` where it lies outside the mapped grid.

## Properties

### Region

> **Region**: [`CodexRegion`](../wiki/DotNet.Astronomy.Record.CodexRegion)`?`

The region at the corner, or `null` where it lies outside the mapped grid.

### X

> **X**: `double`

The corner's galactic X in light years, with Sol at the origin.

### Y

> **Y**: `double`

The corner's galactic Y in light years.

### Z

> **Z**: `double`

The corner's galactic Z in light years.
