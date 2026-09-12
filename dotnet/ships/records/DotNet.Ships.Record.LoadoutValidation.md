[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutValidation

# Record: LoadoutValidation

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:217](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L217)

What a validation found.

## Constructors

### new LoadoutValidation()

> **new LoadoutValidation**(`Valid`, `Complete`, `Issues`)

#### Parameters

##### Valid

`bool`

No structurally invalid mount, repeated key or incompatible module. Only an error clears this.

##### Complete

`bool`

Valid, with the armour and every operational core mount filled. A warning leaves this alone.

##### Issues

`IReadOnlyList<`[`LoadoutIssue`](../wiki/DotNet.Ships.Record.LoadoutIssue)`>`

Every finding, in the order the rules raised them.

## Properties

### Complete

> **Complete**: `bool`

Valid, with the armour and every operational core mount filled. A warning leaves this alone.

### Issues

> **Issues**: `IReadOnlyList<`[`LoadoutIssue`](../wiki/DotNet.Ships.Record.LoadoutIssue)`>`

Every finding, in the order the rules raised them.

### Valid

> **Valid**: `bool`

No structurally invalid mount, repeated key or incompatible module. Only an error clears this.
