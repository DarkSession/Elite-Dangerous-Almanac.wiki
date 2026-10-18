[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ExperimentalEffectEdit

# Record: ExperimentalEffectEdit

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:208](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L208)

The outcome of setting a fitted module's experimental effect.

## Constructors

### new ExperimentalEffectEdit()

> **new ExperimentalEffectEdit**(`Kind`, `ExperimentalEffectSymbol?`, `PreviousExperimentalEffectSymbol?`, `Code?`, `Detail?`)

#### Parameters

##### Kind

[`EngineeringEditKind`](../wiki/DotNet.Ships.Enumeration.EngineeringEditKind)

What the edit did.

##### ExperimentalEffectSymbol

`string?` = `null`

The effect the module carries afterwards, or `null` where it carries none. It is absent on a refusal.

##### PreviousExperimentalEffectSymbol

`string?` = `null`

The effect the module carried before the edit, on a change alone.

##### Code

[`EngineeringEditCode`](../wiki/DotNet.Ships.Enumeration.EngineeringEditCode)`?` = `null`

The stable reason for a refusal.

##### Detail

[`EngineeringEditDetail`](../wiki/DotNet.Ships.Record.EngineeringEditDetail)`?` = `null`

What a refusal describes, which names the article and the request.

## Properties

### Code

> **Code**: [`EngineeringEditCode`](../wiki/DotNet.Ships.Enumeration.EngineeringEditCode)`?`

The stable reason for a refusal.

### Detail

> **Detail**: [`EngineeringEditDetail`](../wiki/DotNet.Ships.Record.EngineeringEditDetail)`?`

What a refusal describes, which names the article and the request.

### ExperimentalEffectSymbol

> **ExperimentalEffectSymbol**: `string?`

The effect the module carries afterwards, or `null` where it carries none. It is absent on a refusal.

### Kind

> **Kind**: [`EngineeringEditKind`](../wiki/DotNet.Ships.Enumeration.EngineeringEditKind)

What the edit did.

### PreviousExperimentalEffectSymbol

> **PreviousExperimentalEffectSymbol**: `string?`

The effect the module carried before the edit, on a change alone.
