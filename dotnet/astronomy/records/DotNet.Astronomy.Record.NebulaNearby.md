[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / NebulaNearby

# Record: NebulaNearby

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/Nebulae.cs:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Astronomy/Nebulae.cs#L58)

One catalogued nebula, and how far it is from a place that was asked about.

## Constructors

### new NebulaNearby()

> **new NebulaNearby**(`Name`, `System`, `X`, `Y`, `Z`, `Type`, `RegionId`, `DistanceLy`)

#### Parameters

##### Name

`string`

The display name.

##### System

`string`

The system the nebula is catalogued at.

##### X

`double`

The system's galactic X in light years, with Sol at the origin.

##### Y

`double`

The system's galactic Y in light years.

##### Z

`double`

The system's galactic Z in light years.

##### Type

[`NebulaType`](../wiki/DotNet.Astronomy.Enumeration.NebulaType)

Which class of nebula this is.

##### RegionId

`int`

The number of the codex region the nebula sits in.

##### DistanceLy

`double`

The straight-line distance from the place asked about, in light years.

## Properties

### DistanceLy

> **DistanceLy**: `double`

The straight-line distance from the place asked about, in light years.

### Name

> **Name**: `string`

The display name.

### RegionId

> **RegionId**: `int`

The number of the codex region the nebula sits in.

### System

> **System**: `string`

The system the nebula is catalogued at.

### Type

> **Type**: [`NebulaType`](../wiki/DotNet.Astronomy.Enumeration.NebulaType)

Which class of nebula this is.

### X

> **X**: `double`

The system's galactic X in light years, with Sol at the origin.

### Y

> **Y**: `double`

The system's galactic Y in light years.

### Z

> **Z**: `double`

The system's galactic Z in light years.
