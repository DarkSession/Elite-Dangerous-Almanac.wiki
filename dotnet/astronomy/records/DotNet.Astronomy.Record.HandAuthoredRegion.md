[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / HandAuthoredRegion

# Record: HandAuthoredRegion

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/HandAuthoredRegions.cs:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Astronomy/HandAuthoredRegions.cs#L27)

A sector the game names by hand, and the space it fills.

## Remarks

Whether the region asks for a permit is not held here. [`PermitLocks`](../wiki/DotNet.Astronomy.Class.PermitLocks) is the one place that reads that, and it takes this name.

## Constructors

### new HandAuthoredRegion()

> **new HandAuthoredRegion**(`Name`, `Spheres`)

#### Parameters

##### Name

`string`

The region name as the game writes it, such as `Pleiades Sector`.

##### Spheres

`IReadOnlyList<`[`HandAuthoredSphere`](../wiki/DotNet.Astronomy.Record.HandAuthoredSphere)`>`

The balls of space the region is the union of.

## Properties

### Name

> **Name**: `string`

The region name as the game writes it, such as `Pleiades Sector`.

### Spheres

> **Spheres**: `IReadOnlyList<`[`HandAuthoredSphere`](../wiki/DotNet.Astronomy.Record.HandAuthoredSphere)`>`

The balls of space the region is the union of.
