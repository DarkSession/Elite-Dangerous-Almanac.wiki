[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / EngineeringAmbiguous

# Record: EngineeringAmbiguous

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:100](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L100)

The source stated a recipe and no modifiers, and both readings of that identity are legitimate. The roll was fitted, because that is what nearly every such block is.

## Constructors

### new EngineeringAmbiguous()

> **new EngineeringAmbiguous**(`Slot`, `SourceSymbol`, `BlueprintSymbol`, `PreEngineeredVariant`)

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

##### PreEngineeredVariant

[`PreEngineeredVariant`](../wiki/DotNet.Ships.Record.PreEngineeredVariant)

The catalogued article the same block describes just as well, which was passed over. Fit it to take that reading instead.

## Properties

### BlueprintSymbol

> **BlueprintSymbol**: `string`

The recipe the source named, in its own spelling.

### PreEngineeredVariant

> **PreEngineeredVariant**: [`PreEngineeredVariant`](../wiki/DotNet.Ships.Record.PreEngineeredVariant)

The catalogued article the same block describes just as well, which was passed over. Fit it to take that reading instead.

### Slot

> **Slot**: `string`

The mount key, in the imported build's own spelling.

### SourceSymbol

> **SourceSymbol**: `string`

The module identity the recipe was stated for.
