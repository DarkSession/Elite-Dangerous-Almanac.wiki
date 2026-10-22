[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleDefaulted

# Record: ModuleDefaulted

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L57)

The hull's stock article was installed in a mount an import keeps filled.

## Constructors

### new ModuleDefaulted()

> **new ModuleDefaulted**(`Slot`, `SourceSymbol`, `ReplacementSymbol`)

#### Parameters

##### Slot

`string`

The mount key, in the normalized build's own spelling.

##### SourceSymbol

`string?`

The identity the mount refused, or `null` when the source named nothing there at all.

##### ReplacementSymbol

`string`

The stock module installed in the mount.

## Properties

### ReplacementSymbol

> **ReplacementSymbol**: `string`

The stock module installed in the mount.

### Slot

> **Slot**: `string`

The mount key, in the normalized build's own spelling.

### SourceSymbol

> **SourceSymbol**: `string?`

The identity the mount refused, or `null` when the source named nothing there at all.
