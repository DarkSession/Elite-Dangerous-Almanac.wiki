[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / AvailableBlueprint

# Record: AvailableBlueprint

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/AvailableBlueprint.cs:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/AvailableBlueprint.cs#L25)

One blueprint a fitted module accepts, and the grades it can be rolled at.

## Constructors

### new AvailableBlueprint()

> **new AvailableBlueprint**(`BlueprintSymbol`, `Grades`, `Route`)

#### Parameters

##### BlueprintSymbol

`string`

The recipe identifier, in the catalogue's own spelling.

##### Grades

`IReadOnlyList<int>`

The grades whose every stat this module carries a base value for, ascending.

##### Route

[`BlueprintRoute`](../wiki/DotNet.Ships.Enumeration.BlueprintRoute)

How the module comes to accept the recipe. The shared module symbol cannot say whether the fitted article was bought from the Mercenary shop, so the route is named rather than assumed.

## Properties

### BlueprintSymbol

> **BlueprintSymbol**: `string`

The recipe identifier, in the catalogue's own spelling.

### Grades

> **Grades**: `IReadOnlyList<int>`

The grades whose every stat this module carries a base value for, ascending.

### Route

> **Route**: [`BlueprintRoute`](../wiki/DotNet.Ships.Enumeration.BlueprintRoute)

How the module comes to accept the recipe. The shared module symbol cannot say whether the fitted article was bought from the Mercenary shop, so the route is named rather than assumed.
