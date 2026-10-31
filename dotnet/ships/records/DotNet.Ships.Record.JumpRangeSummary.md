[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / JumpRangeSummary

# Record: JumpRangeSummary

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:175](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L175)

A build's jump ranges at the loads that matter.

## Constructors

### new JumpRangeSummary()

> **new JumpRangeSummary**(`Max`, `Unladen`, `Laden`, `TotalMax`, `TotalUnladen`, `TotalLaden`)

#### Parameters

##### Max

`double`

The best single jump: no cargo and one jump's fuel aboard, in light-years. This is the figure the game labels the maximum jump range.

##### Unladen

`double`

One jump on a full tank with an empty hold, in light-years.

##### Laden

`double`

One jump on a full tank with a full hold, in light-years.

##### TotalMax

[`TotalRangeDetails`](../wiki/DotNet.Ships.Record.TotalRangeDetails)

The summed range and the jumps on one jump's fuel, empty hold.

##### TotalUnladen

[`TotalRangeDetails`](../wiki/DotNet.Ships.Record.TotalRangeDetails)

The summed range and the jumps on a full tank, empty hold.

##### TotalLaden

[`TotalRangeDetails`](../wiki/DotNet.Ships.Record.TotalRangeDetails)

The summed range and the jumps on a full tank, full hold.

## Properties

### Laden

> **Laden**: `double`

One jump on a full tank with a full hold, in light-years.

### Max

> **Max**: `double`

The best single jump: no cargo and one jump's fuel aboard, in light-years. This is the figure the game labels the maximum jump range.

### TotalLaden

> **TotalLaden**: [`TotalRangeDetails`](../wiki/DotNet.Ships.Record.TotalRangeDetails)

The summed range and the jumps on a full tank, full hold.

### TotalMax

> **TotalMax**: [`TotalRangeDetails`](../wiki/DotNet.Ships.Record.TotalRangeDetails)

The summed range and the jumps on one jump's fuel, empty hold.

### TotalUnladen

> **TotalUnladen**: [`TotalRangeDetails`](../wiki/DotNet.Ships.Record.TotalRangeDetails)

The summed range and the jumps on a full tank, empty hold.

### Unladen

> **Unladen**: `double`

One jump on a full tank with an empty hold, in light-years.
