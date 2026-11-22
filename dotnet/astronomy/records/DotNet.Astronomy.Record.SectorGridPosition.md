[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / SectorGridPosition

# Record: SectorGridPosition

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/SectorName.cs:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/dotnet/src/EliteDangerousAlmanac/Astronomy/SectorName.cs#L19)

Where a sector sits on the galaxy's grid of sector cubes.

## Remarks

One step along an axis is one sector cube of 1280 light years. The X and Z axes hold the whole seven-bit range. A system address carries six bits for Y, so a real system reaches only zero through 63 there, although the naming itself reads all three the same way.

## Constructors

### new SectorGridPosition()

> **new SectorGridPosition**(`SectorX`, `SectorY`, `SectorZ`)

#### Parameters

##### SectorX

`int`

The sector index along the galactic X axis, zero through 127.

##### SectorY

`int`

The sector index along the galactic Y axis.

##### SectorZ

`int`

The sector index along the galactic Z axis, zero through 127.

## Properties

### SectorX

> **SectorX**: `int`

The sector index along the galactic X axis, zero through 127.

### SectorY

> **SectorY**: `int`

The sector index along the galactic Y axis.

### SectorZ

> **SectorZ**: `int`

The sector index along the galactic Z axis, zero through 127.
