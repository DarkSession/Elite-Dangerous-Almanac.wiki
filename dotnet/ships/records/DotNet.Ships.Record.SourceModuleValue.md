[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / SourceModuleValue

# Record: SourceModuleValue

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SourcePurchase.cs:12](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/SourcePurchase.cs#L12)

One mount's captured purchase price, exactly as the source stated it.

## Constructors

### new SourceModuleValue()

> **new SourceModuleValue**(`Slot`, `Item`, `Value`)

#### Parameters

##### Slot

`string`

The mount key, in the source's own spelling.

##### Item

`string`

The module symbol, in the source's own casing.

##### Value

`double`

What the source says was paid for that module, in credits.

## Properties

### Item

> **Item**: `string`

The module symbol, in the source's own casing.

### Slot

> **Slot**: `string`

The mount key, in the source's own spelling.

### Value

> **Value**: `double`

What the source says was paid for that module, in credits.
