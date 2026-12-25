[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutImportOutcome

# Record: LoadoutImportOutcome

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L33)

One change an import made while reading a capture against the catalogues.

## Remarks

A removable mount is emptied of an article the catalogue cannot resolve, and loses an article the game fits to no mount ([`OutfittingModule.Unfittable`](../wiki/DotNet.Ships.Record.OutfittingModule#unfittable-1)), while armour, a core internal, the cargo hatch and the planetary approach suite take the hull's stock article whenever the source left none they can hold. The three engineering outcomes report how a stated recipe was read.

## Constructors

### new LoadoutImportOutcome()

> `protected` `private` **new LoadoutImportOutcome**(`action`, `slot`)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L35)

#### Parameters

##### action

[`LoadoutImportAction`](../wiki/DotNet.Ships.Enumeration.LoadoutImportAction)

##### slot

`string`

## Properties

### Action

> **Action**: [`LoadoutImportAction`](../wiki/DotNet.Ships.Enumeration.LoadoutImportAction)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L42)

Which change or reading this is.

### Slot

> **Slot**: `string`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:45](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L45)

The mount key, in the imported build's own spelling.
