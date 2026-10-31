[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutImportOutcome

# Record: LoadoutImportOutcome

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L29)

One change an import made while reading a capture against the catalogues.

## Remarks

A removable mount is emptied of an article the catalogue cannot resolve, while armour, a core internal, the cargo hatch and the planetary approach suite take the hull's stock article whenever the source left none they can hold. The three engineering outcomes report how a stated recipe was read.

## Constructors

### new LoadoutImportOutcome()

> `protected` `private` **new LoadoutImportOutcome**(`action`, `slot`)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L31)

#### Parameters

##### action

[`LoadoutImportAction`](../wiki/DotNet.Ships.Enumeration.LoadoutImportAction)

##### slot

`string`

## Properties

### Action

> **Action**: [`LoadoutImportAction`](../wiki/DotNet.Ships.Enumeration.LoadoutImportAction)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:38](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L38)

Which change or reading this is.

### Slot

> **Slot**: `string`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L41)

The mount key, in the imported build's own spelling.
