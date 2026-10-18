[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutEvent

# Record: LoadoutEvent

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:118](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L118)

A journal `Loadout` event, which is the data half of a SLEF entry.

## Remarks

Only the hull and the modules are required; every other member is optional. Masses are in tonnes, ranges in light-years and values in credits. The timestamp, the ship identifier, the hull health and the hot flag are deliberately outside this shape, because they name the journal line or describe the capture rather than the fit. A read still accepts an event carrying them.

## Constructors

### new LoadoutEvent()

> **new LoadoutEvent**(`Ship`, `Modules`)

#### Parameters

##### Ship

`string`

The hull's internal identifier, such as `explorer_nx`.

##### Modules

`IReadOnlyList<`[`LoadoutModule`](../wiki/DotNet.Ships.Record.LoadoutModule)`>`

Every fitted module.

## Properties

### CargoCapacity

> **CargoCapacity**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:155](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L155)

The cargo rack capacity, in tonnes.

### Event

> **Event**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:125](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L125)

The journal line's own name, which is `Loadout` when a journal supplied it.

### FuelCapacity

> **FuelCapacity**: [`LoadoutFuelCapacity`](../wiki/DotNet.Ships.Record.LoadoutFuelCapacity)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:165](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L165)

The fuel-tank capacities, in tonnes.

### HullValue

> **HullValue**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:140](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L140)

The hull cost, in credits.

### MaxJumpRange

> **MaxJumpRange**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:160](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L160)

The exporter's own best single-jump range, in light-years.

### Modules

> **Modules**: `IReadOnlyList<`[`LoadoutModule`](../wiki/DotNet.Ships.Record.LoadoutModule)`>`

Every fitted module.

### ModulesValue

> **ModulesValue**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:145](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L145)

The fitted modules' cost, in credits.

### Rebuy

> **Rebuy**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:170](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L170)

The insurance rebuy cost, in credits.

### Ship

> **Ship**: `string`

The hull's internal identifier, such as `explorer_nx`.

### ShipIdent

> **ShipIdent**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:135](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L135)

The player-given ship identification plate.

### ShipName

> **ShipName**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:130](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L130)

The player-given ship name.

### UnladenMass

> **UnladenMass**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:150](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L150)

The hull and module mass with an empty tank and no cargo, in tonnes.
