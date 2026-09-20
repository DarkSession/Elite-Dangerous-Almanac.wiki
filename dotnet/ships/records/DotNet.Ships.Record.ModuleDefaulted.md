[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleDefaulted

# Record: ModuleDefaulted

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L57)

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
