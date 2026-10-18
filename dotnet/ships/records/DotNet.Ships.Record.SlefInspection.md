[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / SlefInspection

# Record: SlefInspection

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L105)

What a tolerant SLEF inspection found.

## Constructors

### new SlefInspection()

> **new SlefInspection**(`Entries`, `Diagnostics`)

#### Parameters

##### Entries

`IReadOnlyList<`[`SlefEntry`](../wiki/DotNet.Ships.Record.SlefEntry)`>`

The valid entries, in the payload's own order.

##### Diagnostics

`IReadOnlyList<`[`SlefDiagnostic`](../wiki/DotNet.Ships.Record.SlefDiagnostic)`>`

One rejection for each rejected entry, in the payload's own order.

## Properties

### Diagnostics

> **Diagnostics**: `IReadOnlyList<`[`SlefDiagnostic`](../wiki/DotNet.Ships.Record.SlefDiagnostic)`>`

One rejection for each rejected entry, in the payload's own order.

### Entries

> **Entries**: `IReadOnlyList<`[`SlefEntry`](../wiki/DotNet.Ships.Record.SlefEntry)`>`

The valid entries, in the payload's own order.
