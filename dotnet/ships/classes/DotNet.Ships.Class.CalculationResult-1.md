[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / CalculationResult\<T\>

# Class: CalculationResult\<T\>

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L82)

A build metric, and the evidence for whether it is complete.

## Type Parameters

### T

The calculated value.

## Remarks

An incomplete result never exposes a misleading partial value, so the value is read through [`TryGetValue`](../wiki/DotNet.Ships.Class.CalculationResult-1#trygetvalue) or through [`Value`](../wiki/DotNet.Ships.Class.CalculationResult-1#value), which refuses an incomplete result rather than answering a default.

## Properties

### Complete

> **Complete**: `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L94)

Whether the calculation produced a value.

### Issues

> **Issues**: `IReadOnlyList<`[`CalculationIssue`](../wiki/DotNet.Ships.Record.CalculationIssue)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:97](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L97)

The missing or unavailable inputs. A complete result names none.

### Value

> **Value**: `T`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:103](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L103)

The calculated value.

#### Exceptions

`InvalidOperationException`

The calculation is incomplete. Read [`Issues`](../wiki/DotNet.Ships.Class.CalculationResult-1#issues) to say why.

## Methods

### TryGetValue()

> **TryGetValue**(`value`): `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:110](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L110)

Reads the value, when the calculation is complete.

#### Parameters

##### value

`out` `T`

The calculated value, or the type's default when it is not.

#### Returns

`bool`

`true` when the calculation is complete.
