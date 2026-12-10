[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / EngineeringUnresolved

# Record: EngineeringUnresolved

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L73)

The source stated engineering with no modifiers, and what it named could not be rolled, so the module keeps the figures of an unengineered one.

## Remarks

An unknown or unoffered blueprint, an unoffered experimental effect, a grade or a quality outside the recipe, and a base stat the catalogues do not carry all read this way. A bought Mercenary article keeps its grade-1 figures instead: https://github.com/Elite-Dangerous-Almanac/Almanac-Core/issues/102.

## Constructors

### new EngineeringUnresolved()

> **new EngineeringUnresolved**(`Slot`, `SourceSymbol`, `BlueprintSymbol`)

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
