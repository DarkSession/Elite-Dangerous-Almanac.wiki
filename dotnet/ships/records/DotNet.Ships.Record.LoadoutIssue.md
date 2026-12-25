[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutIssue

# Record: LoadoutIssue

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:168](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L168)

One validation finding.

## Remarks

Branch on `Code` rather than on `Severity`: one severity covers findings that belong in different places on a panel. The typed members beside the message carry the same figures it quotes, at full precision, for a caller composing its own text.

## Constructors

### new LoadoutIssue()

> **new LoadoutIssue**(`Code`, `Severity`, `Message`)

#### Parameters

##### Code

[`LoadoutIssueCode`](../wiki/DotNet.Ships.Enumeration.LoadoutIssueCode)

Which rule the build breaks.

##### Severity

[`LoadoutIssueSeverity`](../wiki/DotNet.Ships.Enumeration.LoadoutIssueSeverity)

How much the finding says about the build.

##### Message

`string`

The English reading of the finding.

## Properties

### Code

> **Code**: [`LoadoutIssueCode`](../wiki/DotNet.Ships.Enumeration.LoadoutIssueCode)

Which rule the build breaks.

### Count

> **Count**: `int?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:192](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L192)

The modules fitted in that family.

### ExclusionGroup

> **ExclusionGroup**: [`ModuleExclusionGroup`](../wiki/DotNet.Ships.Enumeration.ModuleExclusionGroup)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:186](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L186)

The one-per-ship family two fitted modules share.

### Fit

> **Fit**: [`ModuleFitProblem`](../wiki/DotNet.Ships.Record.ModuleFitProblem)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:201](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L201)

Why the module does not fit, on an incompatible-module finding.

### Limit

> **Limit**: `int?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:195](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L195)

The modules the ship allows in that family.

### LimitGroup

> **LimitGroup**: [`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:189](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L189)

The over-filled per-ship count family.

### Load

> **Load**: [`ThrusterLoad`](../wiki/DotNet.Ships.Enumeration.ThrusterLoad)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:204](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L204)

The lightest load the thrusters cannot move.

### Mass

> **Mass**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:207](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L207)

What the ship weighs at that load, in tonnes, exactly as measured.

### MaxMass

> **MaxMass**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:210](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L210)

What the thrusters are rated to move, in tonnes, exactly as measured.

### Message

> **Message**: `string`

The English reading of the finding.

### PreviousSlot

> **PreviousSlot**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:180](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L180)

The mount the conflicting module already sits in.

### PreviousSymbol

> **PreviousSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:183](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L183)

The conflicting module's own symbol.

### Severity

> **Severity**: [`LoadoutIssueSeverity`](../wiki/DotNet.Ships.Enumeration.LoadoutIssueSeverity)

How much the finding says about the build.

### ShipSymbol

> **ShipSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:198](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L198)

The hull being validated.

### Slot

> **Slot**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:174](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L174)

The mount involved, in the input's own spelling.

### Symbol

> **Symbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:177](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L177)

The module symbol involved.
