[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / BodyOrbit

# Class: BodyOrbit

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs#L54)

Where one orbit takes a body, and how the body turns along it.

## Remarks

Every calculation reads the figures the scan states, and answers `null` where the body states none it can use.

The maths is ported from the Canonn Research Group's [canonn-signals](https://github.com/canonn-science/canonn-signals). See `ATTRIBUTIONS.md` for credit and licence terms.

## Methods

### ClassifyEccentricity()

> `static` **ClassifyEccentricity**(`eccentricity`): [`EccentricityClass`](../wiki/DotNet.Astronomy.Enumeration.EccentricityClass)

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs:85](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs#L85)

How far from a circle one orbit is.

#### Parameters

##### eccentricity

`double`

The eccentricity, from zero upwards.

#### Returns

[`EccentricityClass`](../wiki/DotNet.Astronomy.Enumeration.EccentricityClass)

The class the eccentricity falls in.

#### Exceptions

`ArgumentOutOfRangeException`

The eccentricity is not a finite figure of zero or more.

### EquatorialVelocity()

> `static` **EquatorialVelocity**(`body`): `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs:147](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs#L147)

How fast a body's equator travels as it turns, in metres a second.

#### Parameters

##### body

[`BodyProperties`](../wiki/DotNet.Astronomy.Record.BodyProperties)

The body, as a scan states it.

#### Returns

`double?`

The speed, or `null` where the body states no radius, or a rotation period of zero.

#### Exceptions

`ArgumentNullException`

The body is absent.

### Extents()

> `static` **Extents**(`body`): [`OrbitExtents`](../wiki/DotNet.Astronomy.Record.OrbitExtents)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs:66](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs#L66)

How near and how far one orbit takes a body.

#### Parameters

##### body

[`BodyProperties`](../wiki/DotNet.Astronomy.Record.BodyProperties)

The body, as a scan states it.

#### Returns

[`OrbitExtents`](../wiki/DotNet.Astronomy.Record.OrbitExtents)`?`

The extents, or `null` where the body states no semi-major axis.

#### Remarks

A body that states no eccentricity is read as travelling a circle.

#### Exceptions

`ArgumentNullException`

The body is absent.

### Resonance()

> `static` **Resonance**(`body`): [`SpinOrbitResonance`](../wiki/DotNet.Astronomy.Record.SpinOrbitResonance)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs#L111)

Whether a body's turning and its orbit keep step.

#### Parameters

##### body

[`BodyProperties`](../wiki/DotNet.Astronomy.Record.BodyProperties)

The body, as a scan states it.

#### Returns

[`SpinOrbitResonance`](../wiki/DotNet.Astronomy.Record.SpinOrbitResonance)`?`

The simplest whole-number ratio within a hundredth, or `null` where the body states no usable period or the two keep no such step.

#### Remarks

Both periods are read without their signs, because a body that turns the other way keeps step just the same. Neither term goes above five.

#### Exceptions

`ArgumentNullException`

The body is absent.
