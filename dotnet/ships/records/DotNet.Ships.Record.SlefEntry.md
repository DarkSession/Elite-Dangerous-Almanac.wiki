[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / SlefEntry

# Record: SlefEntry

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:176](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/902a5c03a6268e789d9747e1eadc6bdb76e0aeff/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L176)

One header-and-data pair in a SLEF export.

## Constructors

### new SlefEntry()

> **new SlefEntry**(`Header`, `Data`)

#### Parameters

##### Header

[`SlefHeader`](../wiki/DotNet.Ships.Record.SlefHeader)

Which application produced this entry.

##### Data

[`LoadoutEvent`](../wiki/DotNet.Ships.Record.LoadoutEvent)

The fitted-ship loadout.

## Properties

### Data

> **Data**: [`LoadoutEvent`](../wiki/DotNet.Ships.Record.LoadoutEvent)

The fitted-ship loadout.

### Header

> **Header**: [`SlefHeader`](../wiki/DotNet.Ships.Record.SlefHeader)

Which application produced this entry.
