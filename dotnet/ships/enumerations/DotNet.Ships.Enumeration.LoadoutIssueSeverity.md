[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutIssueSeverity

# Enumeration: LoadoutIssueSeverity

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:41](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L41)

How much one validation finding says about a build.

## Enumeration Members

### Error

> **Error**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:44](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L44)

The input is invalid. This alone makes a build not valid.

### Incomplete

> **Incomplete**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:47](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L47)

A required module is missing, so the build is not operational.

### Warning

> **Warning**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:50](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L50)

The build flies, but not at every load it can carry.
