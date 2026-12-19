[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleLimitIncrease

# Record: ModuleLimitIncrease

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:164](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L164)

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
