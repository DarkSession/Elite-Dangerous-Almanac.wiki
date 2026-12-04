[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / BodyRing

# Record: BodyRing

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L31)

One ring around a scanned body.

## Constructors

### new BodyRing()

> **new BodyRing**(`Name`, `RingClass`, `MassMT`, `InnerRad`, `OuterRad`)

#### Parameters

##### Name

`string`

The ring's own name, such as `Sol 5 A Ring`.

##### RingClass

`string`

The ring's class, such as `eRingClass_Icy`, which decides what its particles are.

##### MassMT

`double`

The ring's mass in megatonnes.

##### InnerRad

`double`

The inner radius in metres.

##### OuterRad

`double`

The outer radius in metres.

## Properties

### InnerRad

> **InnerRad**: `double`

The inner radius in metres.

### MassMT

> **MassMT**: `double`

The ring's mass in megatonnes.

### Name

> **Name**: `string`

The ring's own name, such as `Sol 5 A Ring`.

### OuterRad

> **OuterRad**: `double`

The outer radius in metres.

### RingClass

> **RingClass**: `string`

The ring's class, such as `eRingClass_Icy`, which decides what its particles are.
