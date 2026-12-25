[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleUnfittable

# Record: ModuleUnfittable

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L60)

A module the catalogue resolves, but that the game fits to no mount, was removed. The Kill Warrant Scanners are the example.

## Constructors

### new ModuleUnfittable()

> **new ModuleUnfittable**(`Slot`, `SourceSymbol`)

#### Parameters

##### Slot

`string`

The mount key, in the imported build's own spelling.

##### SourceSymbol

`string`

The unfittable module identity the source named.

## Properties

### Slot

> **Slot**: `string`

The mount key, in the imported build's own spelling.

### SourceSymbol

> **SourceSymbol**: `string`

The unfittable module identity the source named.
