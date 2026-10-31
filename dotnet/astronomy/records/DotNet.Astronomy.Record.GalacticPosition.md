[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / GalacticPosition

# Record: GalacticPosition

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/GalacticPosition.cs:11](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/dotnet/src/EliteDangerousAlmanac/Astronomy/GalacticPosition.cs#L11)

A point in the galaxy, in light years, with Sol at the origin.

## Remarks

This is the frame the player journal, EDSM and Spansh report a system position in, so a caller hands one straight to the naming grid.

## Constructors

### new GalacticPosition()

> **new GalacticPosition**(`X`, `Y`, `Z`)

#### Parameters

##### X

`double`

The galactic X coordinate in light years.

##### Y

`double`

The galactic Y coordinate in light years.

##### Z

`double`

The galactic Z coordinate in light years.

## Properties

### X

> **X**: `double`

The galactic X coordinate in light years.

### Y

> **Y**: `double`

The galactic Y coordinate in light years.

### Z

> **Z**: `double`

The galactic Z coordinate in light years.
