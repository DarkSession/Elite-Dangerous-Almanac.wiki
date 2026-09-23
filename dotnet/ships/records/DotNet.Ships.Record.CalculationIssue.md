[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / CalculationIssue

# Record: CalculationIssue

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L63)

One input or fitted-module state that stopped a build metric.

## Constructors

### new CalculationIssue()

> **new CalculationIssue**(`Field`, `Reason`, `Message`)

#### Parameters

##### Field

[`CalculationField`](../wiki/DotNet.Ships.Enumeration.CalculationField)

The calculation input that is missing or unavailable.

##### Reason

[`CalculationIssueReason`](../wiki/DotNet.Ships.Enumeration.CalculationIssueReason)

Which kind of unavailability this is.

##### Message

`string`

The English reading, for a log or a validation panel.

## Properties

### Field

> **Field**: [`CalculationField`](../wiki/DotNet.Ships.Enumeration.CalculationField)

The calculation input that is missing or unavailable.

### Message

> **Message**: `string`

The English reading, for a log or a validation panel.

### Reason

> **Reason**: [`CalculationIssueReason`](../wiki/DotNet.Ships.Enumeration.CalculationIssueReason)

Which kind of unavailability this is.

### Slot

> **Slot**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L69)

The mount holding the incomplete module, when the input belongs to a module.

### Symbol

> **Symbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutCalculations.cs#L72)

The module symbol, when the input belongs to a module.
