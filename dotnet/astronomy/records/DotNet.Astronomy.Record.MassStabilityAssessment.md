[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / MassStabilityAssessment

# Record: MassStabilityAssessment

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L33)

A star that weighs more than its class should allow.

## Constructors

### new MassStabilityAssessment()

> **new MassStabilityAssessment**(`Limit`, `LimitSolarMasses`, `Severity`)

#### Parameters

##### Limit

[`MassStabilityLimit`](../wiki/DotNet.Astronomy.Enumeration.MassStabilityLimit)

The limit the star has passed.

##### LimitSolarMasses

`double`

The limit itself, in solar masses.

##### Severity

[`MassStabilitySeverity`](../wiki/DotNet.Astronomy.Enumeration.MassStabilitySeverity)

How far past the limit the star sits.

## Properties

### Limit

> **Limit**: [`MassStabilityLimit`](../wiki/DotNet.Astronomy.Enumeration.MassStabilityLimit)

The limit the star has passed.

### LimitSolarMasses

> **LimitSolarMasses**: `double`

The limit itself, in solar masses.

### Severity

> **Severity**: [`MassStabilitySeverity`](../wiki/DotNet.Astronomy.Enumeration.MassStabilitySeverity)

How far past the limit the star sits.
