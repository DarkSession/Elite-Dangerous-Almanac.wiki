[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / RocheLimits

# Record: RocheLimits

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyPhysics.cs:15](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyPhysics.cs#L15)

The two distances at which one body pulls another apart.

## Constructors

### new RocheLimits()

> **new RocheLimits**(`Rigid`, `Fluid`)

#### Parameters

##### Rigid

`double`

The limit for a body held together by its own strength, in metres. A solid moon can hold together inside it.

##### Fluid

`double`

The limit for a body held together by gravity alone, in metres. Nothing survives inside it, which is why a ring sits there rather than a moon.

## Properties

### Fluid

> **Fluid**: `double`

The limit for a body held together by gravity alone, in metres. Nothing survives inside it, which is why a ring sits there rather than a moon.

### Rigid

> **Rigid**: `double`

The limit for a body held together by its own strength, in metres. A solid moon can hold together inside it.
