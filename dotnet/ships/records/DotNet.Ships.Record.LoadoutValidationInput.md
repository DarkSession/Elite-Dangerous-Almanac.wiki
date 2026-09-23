[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutValidationInput

# Record: LoadoutValidationInput

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:280](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L280)

What a validation reads.

## Constructors

### new LoadoutValidationInput()

> **new LoadoutValidationInput**(`ShipSymbol`, `Slots`, `Modules`)

#### Parameters

##### ShipSymbol

`string`

The hull symbol.

##### Slots

`IReadOnlyList<`[`BuildSlot`](../wiki/DotNet.Ships.Record.BuildSlot)`>`

The hull's expanded mounts.

##### Modules

`IReadOnlyList<`[`ValidationModule`](../wiki/DotNet.Ships.Record.ValidationModule)`>`

The fitted modules. A repeated mount key must be kept here so it can be reported.

## Properties

### Mass

> **Mass**: [`LoadoutMass`](../wiki/DotNet.Ships.Record.LoadoutMass)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:289](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L289)

What the assembled ship weighs, for the one rule that reads a figure. Leave it out to check the structure alone.

### Modules

> **Modules**: `IReadOnlyList<`[`ValidationModule`](../wiki/DotNet.Ships.Record.ValidationModule)`>`

The fitted modules. A repeated mount key must be kept here so it can be reported.

### ShipSymbol

> **ShipSymbol**: `string`

The hull symbol.

### Slots

> **Slots**: `IReadOnlyList<`[`BuildSlot`](../wiki/DotNet.Ships.Record.BuildSlot)`>`

The hull's expanded mounts.
