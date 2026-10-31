[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / MobilityCapacitorMetrics

# Record: MobilityCapacitorMetrics

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/MobilityCapacitor.cs:12](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/MobilityCapacitor.cs#L12)

Speed and rotation rates at one ENG-pip allocation.

## Constructors

### new MobilityCapacitorMetrics()

> **new MobilityCapacitorMetrics**(`EnginesPips`, `Speed`, `Pitch`, `Roll`, `Yaw`)

#### Parameters

##### EnginesPips

`double`

The pips assigned to ENG for this result, from zero through four.

##### Speed

`double`

The top speed at this mass and allocation, in metres per second.

##### Pitch

`double`

The pitch rate at this mass and allocation, in degrees per second.

##### Roll

`double`

The roll rate at this mass and allocation, in degrees per second.

##### Yaw

`double`

The yaw rate at this mass and allocation, in degrees per second.

## Properties

### EnginesPips

> **EnginesPips**: `double`

The pips assigned to ENG for this result, from zero through four.

### Pitch

> **Pitch**: `double`

The pitch rate at this mass and allocation, in degrees per second.

### Roll

> **Roll**: `double`

The roll rate at this mass and allocation, in degrees per second.

### Speed

> **Speed**: `double`

The top speed at this mass and allocation, in metres per second.

### Yaw

> **Yaw**: `double`

The yaw rate at this mass and allocation, in degrees per second.
