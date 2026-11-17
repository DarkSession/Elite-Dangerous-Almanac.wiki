[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / EngineeringAmbiguous

# Record: EngineeringAmbiguous

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:87](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L87)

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
