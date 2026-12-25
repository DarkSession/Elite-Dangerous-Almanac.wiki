[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / StarPhysics

# Class: StarPhysics

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:93](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L93)

What a scanned star burns, weighs and turns at.

## Remarks

Every calculation reads the figures the scan states, and answers `null` where the star states none it can use.

The maths is ported from the Canonn Research Group's [canonn-signals](https://github.com/canonn-science/canonn-signals). See `ATTRIBUTIONS.md` for credit and licence terms.

## Fields

### ChandrasekharLimitSolarMasses

> `const` **ChandrasekharLimitSolarMasses**: `double` = `1.44`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:102](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L102)

The mass above which a white dwarf cannot hold itself up, in solar masses.

### NeutronStarMassDropOffSolarMasses

> `const` **NeutronStarMassDropOffSolarMasses**: `double` = `2.51`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:108](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L108)

The mass above which the game states no neutron star, in solar masses.

### SolarRadius

> `const` **SolarRadius**: `double` = `695_700_000`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:99](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L99)

The Sun's radius, in metres.

### SpeedOfLight

> `const` **SpeedOfLight**: `double` = `299_792_458`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:96](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L96)

The speed of light, in metres a second.

### TovLimitSolarMasses

> `const` **TovLimitSolarMasses**: `double` = `2.17`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L105)

The mass above which a neutron star is expected to collapse, in solar masses.

## Methods

### AbsoluteBolometricMagnitude()

> `static` **AbsoluteBolometricMagnitude**(`body`): `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:146](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L146)

How bright a star is across every wavelength.

#### Parameters

##### body

[`BodyProperties`](../wiki/DotNet.Astronomy.Record.BodyProperties)

The star, as a scan states it.

#### Returns

`double?`

The magnitude, or `null` where the star states no radius or no temperature.

#### Remarks

This is the whole output rather than the visible part, so it differs from the absolute magnitude the scan itself states.

#### Exceptions

`ArgumentNullException`

The star is absent.

### AssessMassStability()

> `static` **AssessMassStability**(`body`): [`MassStabilityAssessment`](../wiki/DotNet.Astronomy.Record.MassStabilityAssessment)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:179](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L179)

Whether a star weighs more than its class should allow.

#### Parameters

##### body

[`BodyProperties`](../wiki/DotNet.Astronomy.Record.BodyProperties)

The star, as a scan states it.

#### Returns

[`MassStabilityAssessment`](../wiki/DotNet.Astronomy.Record.MassStabilityAssessment)`?`

The limit it has passed, or `null` where it has passed none, or the star states no mass or no class.

#### Exceptions

`ArgumentNullException`

The star is absent.

### ClassifyNeutronStar()

> `static` **ClassifyNeutronStar**(`body`): [`NeutronStarClass`](../wiki/DotNet.Astronomy.Enumeration.NeutronStarClass)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:226](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L226)

What kind of neutron star a scan describes.

#### Parameters

##### body

[`BodyProperties`](../wiki/DotNet.Astronomy.Record.BodyProperties)

The star, as a scan states it.

#### Returns

[`NeutronStarClass`](../wiki/DotNet.Astronomy.Enumeration.NeutronStarClass)`?`

The class, or `null` where the star states no mass, no rotation period or no absolute magnitude.

#### Remarks

The rotation period is read without its sign, because a star that turns the other way turns just as fast.

#### Exceptions

`ArgumentNullException`

The star is absent.

### MainSequenceLifetime()

> `static` **MainSequenceLifetime**(`body`): `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:127](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L127)

How long a star burns on the main sequence, in millions of years.

#### Parameters

##### body

[`BodyProperties`](../wiki/DotNet.Astronomy.Record.BodyProperties)

The star, as a scan states it.

#### Returns

`double?`

The lifetime, or `null` where the star states no mass.

#### Exceptions

`ArgumentNullException`

The star is absent.

### SchwarzschildRadius()

> `static` **SchwarzschildRadius**(`body`): `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:164](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L164)

How small a body must be squeezed to become a black hole, in metres.

#### Parameters

##### body

[`BodyProperties`](../wiki/DotNet.Astronomy.Record.BodyProperties)

The body, as a scan states it.

#### Returns

`double?`

The radius, or `null` where the body states no mass.

#### Exceptions

`ArgumentNullException`

The body is absent.
