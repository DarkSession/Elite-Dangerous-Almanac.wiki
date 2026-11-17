[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleLimitUsage

# Record: ModuleLimitUsage

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs#L34)

One per-ship limit family's resolved allowance and fitted usage.

## Constructors

### new ModuleLimitUsage()

> **new ModuleLimitUsage**(`Group`, `BaseLimit`, `Increase`, `Limit`, `Count`, `Excess`)

#### Parameters

##### Group

[`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)

The limit family.

##### BaseLimit

`int`

The allowance before any fitted increase.

##### Increase

`int`

The sum of the increases the fitted modules grant.

##### Limit

`int`

The effective allowance, which is the base and the increase together.

##### Count

`int`

The fitted modules consuming the allowance.

##### Excess

`int`

The modules above the effective allowance, and none where the build is within it.

## Properties

### BaseLimit

> **BaseLimit**: `int`

The allowance before any fitted increase.

### Count

> **Count**: `int`

The fitted modules consuming the allowance.

### Excess

> **Excess**: `int`

The modules above the effective allowance, and none where the build is within it.

### Group

> **Group**: [`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)

The limit family.

### Increase

> **Increase**: `int`

The sum of the increases the fitted modules grant.

### Limit

> **Limit**: `int`

The effective allowance, which is the base and the increase together.
