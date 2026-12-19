[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BuildLoad

# Record: BuildLoad

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:15](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L15)

A fuel and cargo load one calculation runs at.

## Constructors

### new BuildLoad()

> **new BuildLoad**(`Fuel?`, `Cargo?`)

#### Parameters

##### Fuel

`double?` = `null`

The main-tank fuel carried, in tonnes. Leave it absent for a full main tank.

##### Cargo

`double?` = `null`

The cargo carried, in tonnes. Leave it absent for an empty hold.

## Properties

### Cargo

> **Cargo**: `double?`

The cargo carried, in tonnes. Leave it absent for an empty hold.

### Fuel

> **Fuel**: `double?`

The main-tank fuel carried, in tonnes. Leave it absent for a full main tank.
