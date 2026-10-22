[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ThrusterLoad

# Enumeration: ThrusterLoad

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L58)

A load a thruster rating is read against, lightest first.

## Remarks

A ship cannot undock without fuel, so failing dry or unladen is an error. Failing only laden is a warning, because the hold is the one load a pilot chooses.

## Enumeration Members

### Dry

> **Dry**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L61)

The fit alone: hull and modules, an empty tank and no cargo.

### Unladen

> **Unladen**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:64](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L64)

The fit with a full main tank, which is what an outfitting tool calls unladen.

### Laden

> **Laden**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L67)

The fit with a full tank and a full hold.
