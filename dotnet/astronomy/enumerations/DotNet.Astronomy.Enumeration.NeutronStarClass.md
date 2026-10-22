[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / NeutronStarClass

# Enumeration: NeutronStarClass

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L51)

What kind of neutron star one scan describes.

## Remarks

The class follows the rotation period, and the heavier ones are set apart by mass. An ultra-long-period star is told from a magnetar by its absolute magnitude.

The scheme is the Canonn Research Group's own, and the bands are cut at 10 ms, 5 s, 30 s and one hour of rotation period. The anomalous-mass classes mark a star heavier than 2.1 solar masses. The two ultra-long-period classes are split by absolute magnitude rather than by mass: brighter than magnitude 10 reads as a magnetar.

## Enumeration Members

### MillisecondPulsar

> **MillisecondPulsar**

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L54)

A pulsar turning faster than a hundred times a second.

### HyperMassiveMillisecondPulsar

> **HyperMassiveMillisecondPulsar**

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L57)

A millisecond pulsar heavier than any such star should be.

### StandardPulsar

> **StandardPulsar**

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L60)

A pulsar turning within five seconds.

### AnomalousMassPulsar

> **AnomalousMassPulsar**

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L63)

A standard pulsar heavier than any such star should be.

### SlowPeriodPulsar

> **SlowPeriodPulsar**

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:66](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L66)

A pulsar turning within thirty seconds.

### AnomalousMassSlowPeriodPulsar

> **AnomalousMassSlowPeriodPulsar**

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L69)

A slow-period pulsar heavier than any such star should be.

### UltraLongPeriodMagnetar

> **UltraLongPeriodMagnetar**

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L72)

A star turning within the hour, and bright enough to be a magnetar.

### UltraLongPeriodPulsar

> **UltraLongPeriodPulsar**

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L75)

A star turning within the hour.

### AnomalousSlowRotator

> **AnomalousSlowRotator**

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Astronomy/StarPhysics.cs#L78)

A star that takes more than an hour to turn once.
