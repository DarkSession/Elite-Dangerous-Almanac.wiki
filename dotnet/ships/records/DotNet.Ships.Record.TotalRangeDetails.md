[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / TotalRangeDetails

# Record: TotalRangeDetails

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/JumpRange.cs:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/JumpRange.cs#L30)

A multi-jump tank range and the number of jumps that produce it.

## Constructors

### new TotalRangeDetails()

> **new TotalRangeDetails**(`Range`, `Jumps`)

#### Parameters

##### Range

`double`

The sum of the successive jumps as the tank drains, in light-years.

##### Jumps

`int`

The jumps made before the available fuel is exhausted.

## Properties

### Jumps

> **Jumps**: `int`

The jumps made before the available fuel is exhausted.

### Range

> **Range**: `double`

The sum of the successive jumps as the tank drains, in light-years.
