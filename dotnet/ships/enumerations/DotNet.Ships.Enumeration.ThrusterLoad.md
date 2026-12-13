[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ThrusterLoad

# Enumeration: ThrusterLoad

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:55](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L55)

A load a thruster rating is read against, lightest first.

## Remarks

Failing at any of the three is an error: the game does not let a ship fit thrusters rated below a load it can reach.

## Enumeration Members

### Dry

> **Dry**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L58)

The fit alone: hull and modules, an empty tank and no cargo.

### Unladen

> **Unladen**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L61)

The fit with a full main tank, which is what an outfitting tool calls unladen.

### Laden

> **Laden**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:64](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L64)

The fit with a full tank and a full hold.
