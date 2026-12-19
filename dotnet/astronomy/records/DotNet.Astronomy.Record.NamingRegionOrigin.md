[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / NamingRegionOrigin

# Record: NamingRegionOrigin

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/NamingRegionOrigins.cs:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Astronomy/NamingRegionOrigins.cs#L19)

Where one naming region starts, and how far it reaches.

## Remarks

Internal units are thirty-seconds of a light year, counted from the galaxy corner.

## Constructors

### new NamingRegionOrigin()

> **new NamingRegionOrigin**(`Name`, `X`, `Y`, `Z`, `SizeX`, `SizeY`, `SizeZ`)

#### Parameters

##### Name

`string`

The region name, as catalogued.

##### X

`double`

The starting X coordinate in internal units.

##### Y

`double`

The starting Y coordinate in internal units.

##### Z

`double`

The starting Z coordinate in internal units.

##### SizeX

`double`

How far the region reaches along X, in internal units.

##### SizeY

`double`

How far the region reaches along Y, in internal units.

##### SizeZ

`double`

How far the region reaches along Z, in internal units.

## Properties

### Name

> **Name**: `string`

The region name, as catalogued.

### SizeX

> **SizeX**: `double`

How far the region reaches along X, in internal units.

### SizeY

> **SizeY**: `double`

How far the region reaches along Y, in internal units.

### SizeZ

> **SizeZ**: `double`

How far the region reaches along Z, in internal units.

### X

> **X**: `double`

The starting X coordinate in internal units.

### Y

> **Y**: `double`

The starting Y coordinate in internal units.

### Z

> **Z**: `double`

The starting Z coordinate in internal units.
