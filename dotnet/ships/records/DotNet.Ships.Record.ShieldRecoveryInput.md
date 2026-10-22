[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ShieldRecoveryInput

# Record: ShieldRecoveryInput

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs:20](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs#L20)

Everything a recovery calculation needs about a powered shield and SYS capacitor.

## Remarks

Every figure must be finite and zero or more.

## Constructors

### new ShieldRecoveryInput()

> **new ShieldRecoveryInput**(`Strength`, `RegenRate`, `BrokenRegenRate`, `DistributorDraw`, `SystemsCapacity`, `SystemsRecharge`)

#### Parameters

##### Strength

`double`

The total shield strength, reinforcement included, in megajoules.

##### RegenRate

`double`

The generator's regeneration rate while the shield is raised, in megajoules per second.

##### BrokenRegenRate

`double`

The generator's regeneration rate while the shield is broken, in megajoules per second.

##### DistributorDraw

`double`

The SYS-capacitor energy spent per megajoule regenerated.

##### SystemsCapacity

`double`

The SYS capacity, which is zero when no distributor is fitted.

##### SystemsRecharge

`double`

The largest SYS recharge rate, per second.

## Properties

### BrokenRegenRate

> **BrokenRegenRate**: `double`

The generator's regeneration rate while the shield is broken, in megajoules per second.

### DistributorDraw

> **DistributorDraw**: `double`

The SYS-capacitor energy spent per megajoule regenerated.

### RegenRate

> **RegenRate**: `double`

The generator's regeneration rate while the shield is raised, in megajoules per second.

### Strength

> **Strength**: `double`

The total shield strength, reinforcement included, in megajoules.

### SystemsCapacity

> **SystemsCapacity**: `double`

The SYS capacity, which is zero when no distributor is fitted.

### SystemsRecharge

> **SystemsRecharge**: `double`

The largest SYS recharge rate, per second.
