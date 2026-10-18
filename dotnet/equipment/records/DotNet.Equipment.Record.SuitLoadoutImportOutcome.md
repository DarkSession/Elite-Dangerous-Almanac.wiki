[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / SuitLoadoutImportOutcome

# Record: SuitLoadoutImportOutcome

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/SuitLoadout.cs:112](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Equipment/SuitLoadout.cs#L112)

One thing a read loadout passed over, and what it was.

## Constructors

### new SuitLoadoutImportOutcome()

> **new SuitLoadoutImportOutcome**(`Action`, `Mount`, `SourceSymbol`)

#### Parameters

##### Action

[`SuitLoadoutImportAction`](../wiki/DotNet.Equipment.Enumeration.SuitLoadoutImportAction)

Why the entry was passed over.

##### Mount

`string?`

The mount the entry names, in the event's own spelling. A suit modification names none.

##### SourceSymbol

`string`

The symbol the event states, in its own spelling.

## Properties

### Action

> **Action**: [`SuitLoadoutImportAction`](../wiki/DotNet.Equipment.Enumeration.SuitLoadoutImportAction)

Why the entry was passed over.

### Mount

> **Mount**: `string?`

The mount the entry names, in the event's own spelling. A suit modification names none.

### SourceSymbol

> **SourceSymbol**: `string`

The symbol the event states, in its own spelling.
