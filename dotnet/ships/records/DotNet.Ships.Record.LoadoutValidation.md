[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutValidation

# Record: LoadoutValidation

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:222](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L222)

What a validation found.

## Constructors

### new LoadoutValidation()

> **new LoadoutValidation**(`Valid`, `Complete`, `Issues`)

#### Parameters

##### Valid

`bool`

No structurally invalid mount, repeated key, incompatible module or thruster overload. Only an error clears this.

##### Complete

`bool`

Valid, with the armour and every operational core mount filled. Any issue clears this.

##### Issues

`IReadOnlyList<`[`LoadoutIssue`](../wiki/DotNet.Ships.Record.LoadoutIssue)`>`

Every finding, in the order the rules raised them.

## Properties

### Complete

> **Complete**: `bool`

Valid, with the armour and every operational core mount filled. Any issue clears this.

### Issues

> **Issues**: `IReadOnlyList<`[`LoadoutIssue`](../wiki/DotNet.Ships.Record.LoadoutIssue)`>`

Every finding, in the order the rules raised them.

### Valid

> **Valid**: `bool`

No structurally invalid mount, repeated key, incompatible module or thruster overload. Only an error clears this.
