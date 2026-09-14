[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleLimitIncrease

# Record: ModuleLimitIncrease

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:164](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/362210e98b334cd7575d0734301c66c8bd2d17bd/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L164)

A fitted module's increase to one limit-group allowance.

## Constructors

### new ModuleLimitIncrease()

> **new ModuleLimitIncrease**(`Group`, `Amount`)

#### Parameters

##### Group

[`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)

The limit family whose allowance rises.

##### Amount

`int`

Additional modules allowed, as a whole-module count of 1 or more.

## Properties

### Amount

> **Amount**: `int`

Additional modules allowed, as a whole-module count of 1 or more.

### Group

> **Group**: [`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)

The limit family whose allowance rises.
