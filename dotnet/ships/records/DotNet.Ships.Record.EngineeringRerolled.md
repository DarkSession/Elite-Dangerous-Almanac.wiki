[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / EngineeringRerolled

# Record: EngineeringRerolled

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:106](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L106)

The source stated modifiers that move no stat this module has, and named no catalogued article, so the recipe stated beside them was rolled in their place.

## Remarks

An empty modifier list, and labels the catalogues model nothing for, both read this way. Without the reroll the module would publish unengineered figures while reporting that it is engineered. The source's own modifier block is gone from the build.

## Constructors

### new EngineeringRerolled()

> **new EngineeringRerolled**(`Slot`, `SourceSymbol`, `BlueprintSymbol`)

#### Parameters

##### Slot

`string`

The mount key, in the imported build's own spelling.

##### SourceSymbol

`string`

The module identity the recipe was stated for.

##### BlueprintSymbol

`string`

The recipe the source named, in its own spelling.

## Properties

### BlueprintSymbol

> **BlueprintSymbol**: `string`

The recipe the source named, in its own spelling.

### Slot

> **Slot**: `string`

The mount key, in the imported build's own spelling.

### SourceSymbol

> **SourceSymbol**: `string`

The module identity the recipe was stated for.
