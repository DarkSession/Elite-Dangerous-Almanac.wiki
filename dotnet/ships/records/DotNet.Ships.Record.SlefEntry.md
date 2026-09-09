[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / SlefEntry

# Record: SlefEntry

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs:176](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/dotnet/src/EliteDangerousAlmanac/Ships/SlefRecords.cs#L176)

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
