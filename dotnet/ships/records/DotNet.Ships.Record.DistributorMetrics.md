[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / DistributorMetrics

# Record: DistributorMetrics

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs:55](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs#L55)

All three capacitor figures for one power distributor and pip allocation.

## Constructors

### new DistributorMetrics()

> **new DistributorMetrics**(`Systems`, `Engines`, `Weapons`, `Pips`)

#### Parameters

##### Systems

[`DistributorCapacitorMetrics`](../wiki/DotNet.Ships.Record.DistributorCapacitorMetrics)

The SYS-capacitor capacity and recharge.

##### Engines

[`DistributorCapacitorMetrics`](../wiki/DotNet.Ships.Record.DistributorCapacitorMetrics)

The ENG-capacitor capacity and recharge.

##### Weapons

[`DistributorCapacitorMetrics`](../wiki/DotNet.Ships.Record.DistributorCapacitorMetrics)

The WEP-capacitor capacity and recharge.

##### Pips

[`DistributorPips`](../wiki/DotNet.Ships.Record.DistributorPips)

The pip allocation the three recharge rates were calculated at.

## Properties

### Engines

> **Engines**: [`DistributorCapacitorMetrics`](../wiki/DotNet.Ships.Record.DistributorCapacitorMetrics)

The ENG-capacitor capacity and recharge.

### Pips

> **Pips**: [`DistributorPips`](../wiki/DotNet.Ships.Record.DistributorPips)

The pip allocation the three recharge rates were calculated at.

### Systems

> **Systems**: [`DistributorCapacitorMetrics`](../wiki/DotNet.Ships.Record.DistributorCapacitorMetrics)

The SYS-capacitor capacity and recharge.

### Weapons

> **Weapons**: [`DistributorCapacitorMetrics`](../wiki/DotNet.Ships.Record.DistributorCapacitorMetrics)

The WEP-capacitor capacity and recharge.
