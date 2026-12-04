[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / AbsoluteBoxel

# Record: AbsoluteBoxel

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/SystemAddress.cs:15](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Astronomy/SystemAddress.cs#L15)

Where a boxel sits on the grid of boxels of its own size.

## Remarks

These are counts of boxels from the galaxy corner, not light years. One step is one boxel edge, which [`MassCode.BoxelEdgeLy`](../wiki/DotNet.Astronomy.Class.MassCode#boxeledgely) reads for a size class.

## Constructors

### new AbsoluteBoxel()

> **new AbsoluteBoxel**(`X`, `Y`, `Z`)

#### Parameters

##### X

`int`

The boxel index along the galactic X axis.

##### Y

`int`

The boxel index along the galactic Y axis.

##### Z

`int`

The boxel index along the galactic Z axis.

## Properties

### X

> **X**: `int`

The boxel index along the galactic X axis.

### Y

> **Y**: `int`

The boxel index along the galactic Y axis.

### Z

> **Z**: `int`

The boxel index along the galactic Z axis.
