[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / SlefInspection

# Record: SlefInspection

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs:105](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/dotnet/src/EliteDangerousAlmanac/Ships/SlefDiagnostics.cs#L105)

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
