[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / StandardLoadFigures

# Record: StandardLoadFigures

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:42](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L42)

What one standard load carries, and what the ship weighs carrying it.

## Remarks

This is the mass the jump and the mobility calculations run on, so it is the figure to show beside them rather than one a caller reassembles. The reserve tank is not in it. The game's own statistics panel counts the reserve in the current mass it shows, and neither calculation here does, so add the hull's reserve to match the panel.

## Constructors

### new StandardLoadFigures()

> **new StandardLoadFigures**(`Fuel`, `Cargo`, `Mass`)

#### Parameters

##### Fuel

`double`

The main-tank fuel carried, in tonnes.

##### Cargo

`double`

The cargo carried, in tonnes.

##### Mass

`double`

What the ship weighs at this load, in tonnes: the unladen mass plus the fuel and the cargo.

## Properties

### Cargo

> **Cargo**: `double`

The cargo carried, in tonnes.

### Fuel

> **Fuel**: `double`

The main-tank fuel carried, in tonnes.

### Load

> **Load**: [`BuildLoad`](../wiki/DotNet.Ships.Record.BuildLoad)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:45](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L45)

This load as the options a calculation takes.

### Mass

> **Mass**: `double`

What the ship weighs at this load, in tonnes: the unladen mass plus the fuel and the cargo.
