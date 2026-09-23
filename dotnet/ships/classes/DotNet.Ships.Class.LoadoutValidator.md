[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutValidator

# Class: LoadoutValidator

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:297](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L297)

Structural validation for a fitted build.

## Remarks

Every rule but one reads the structure alone, so this loads no catalogue. The exception is the thruster rating, which is read against the ship's stated mass.

## Methods

### Validate()

> `static` **Validate**(`input`): [`LoadoutValidation`](../wiki/DotNet.Ships.Record.LoadoutValidation)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:316](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L316)

Validates a resolved fitted build.

#### Parameters

##### input

[`LoadoutValidationInput`](../wiki/DotNet.Ships.Record.LoadoutValidationInput)

The hull layout, the resolved module classifications and the mass.

#### Returns

[`LoadoutValidation`](../wiki/DotNet.Ships.Record.LoadoutValidation)

Structural validity, operational completeness, and every finding.

#### Remarks

The thruster rating is weighed against each load the input can state, and the lightest load that is already too heavy is the one reported. The loads only grow, so reporting the heavier ones as well would say the same thing three times, each less true than the last.

#### Exceptions

`ArgumentNullException`

`input` is `null`.

`ArgumentOutOfRangeException`

A figure in the mass, or a module's thruster rating, is stated and is not a finite number of zero or more.
