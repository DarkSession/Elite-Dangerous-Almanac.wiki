[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / DecodedSystemAddress

# Record: DecodedSystemAddress

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/SystemAddress.cs:23](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Astronomy/SystemAddress.cs#L23)

The parts one system address holds.

## Constructors

### new DecodedSystemAddress()

> **new DecodedSystemAddress**(`SizeClass`, `SectorGridPosition`, `BoxelCode`, `Sequence`, `AbsoluteBoxel`)

#### Parameters

##### SizeClass

`int`

The size class, zero through seven.

##### SectorGridPosition

[`SectorGridPosition`](../wiki/DotNet.Astronomy.Record.SectorGridPosition)

The sector's place on the galaxy grid.

##### BoxelCode

`int`

The boxel's base-26 code inside that sector.

##### Sequence

`long`

The system's own number inside the boxel.

##### AbsoluteBoxel

[`AbsoluteBoxel`](../wiki/DotNet.Astronomy.Record.AbsoluteBoxel)

The boxel's place on the grid of boxels of its size.

## Properties

### AbsoluteBoxel

> **AbsoluteBoxel**: [`AbsoluteBoxel`](../wiki/DotNet.Astronomy.Record.AbsoluteBoxel)

The boxel's place on the grid of boxels of its size.

### BoxelCode

> **BoxelCode**: `int`

The boxel's base-26 code inside that sector.

### SectorGridPosition

> **SectorGridPosition**: [`SectorGridPosition`](../wiki/DotNet.Astronomy.Record.SectorGridPosition)

The sector's place on the galaxy grid.

### Sequence

> **Sequence**: `long`

The system's own number inside the boxel.

### SizeClass

> **SizeClass**: `int`

The size class, zero through seven.
