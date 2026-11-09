[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutIssue

# Record: LoadoutIssue

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:163](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L163)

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

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:187](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L187)

The modules fitted in that family.

### ExclusionGroup

> **ExclusionGroup**: [`ModuleExclusionGroup`](../wiki/DotNet.Ships.Enumeration.ModuleExclusionGroup)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:181](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L181)

The one-per-ship family two fitted modules share.

### Fit

> **Fit**: [`ModuleFitProblem`](../wiki/DotNet.Ships.Record.ModuleFitProblem)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:196](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L196)

Why the module does not fit, on an incompatible-module finding.

### Limit

> **Limit**: `int?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:190](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L190)

The modules the ship allows in that family.

### LimitGroup

> **LimitGroup**: [`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:184](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L184)

The over-filled per-ship count family.

### Load

> **Load**: [`ThrusterLoad`](../wiki/DotNet.Ships.Enumeration.ThrusterLoad)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:199](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L199)

The lightest load the thrusters cannot move.

### Mass

> **Mass**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:202](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L202)

What the ship weighs at that load, in tonnes, exactly as measured.

### MaxMass

> **MaxMass**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:205](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L205)

What the thrusters are rated to move, in tonnes, exactly as measured.

### Message

> **Message**: `string`

The English reading of the finding.

### PreviousSlot

> **PreviousSlot**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:175](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L175)

The mount the conflicting module already sits in.

### PreviousSymbol

> **PreviousSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:178](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L178)

The conflicting module's own symbol.

### Severity

> **Severity**: [`LoadoutIssueSeverity`](../wiki/DotNet.Ships.Enumeration.LoadoutIssueSeverity)

How much the finding says about the build.

### ShipSymbol

> **ShipSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:193](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L193)

The hull being validated.

### Slot

> **Slot**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:169](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L169)

The mount involved, in the input's own spelling.

### Symbol

> **Symbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:172](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L172)

The module symbol involved.
