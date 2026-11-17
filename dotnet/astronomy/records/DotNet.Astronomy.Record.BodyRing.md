[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / BodyRing

# Record: BodyRing

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L31)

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
