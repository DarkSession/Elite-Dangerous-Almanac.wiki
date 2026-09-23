[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / HullReinforcementParams

# Record: HullReinforcementParams

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs:23](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs#L23)

One fitted hull reinforcement package, the Guardian and meta-alloy ones included.

## Constructors

### new HullReinforcementParams()

> **new HullReinforcementParams**(`HullReinforcement?`, `HullBoost?`, `Resistances?`)

#### Parameters

##### HullReinforcement

`double` = `0`

The hull hit points the package adds.

##### HullBoost

`double` = `0`

Extra armour as a fraction of the hull's base armour, when the package has been engineered for it. A stock package has none, because in game the engineering modifier is the whole bonus.

##### Resistances

[`DamageTypeValues`](../wiki/DotNet.Ships.Record.DamageTypeValues)`?` = `null`

The package's own resistances, as fractions.

## Properties

### HullBoost

> **HullBoost**: `double`

Extra armour as a fraction of the hull's base armour, when the package has been engineered for it. A stock package has none, because in game the engineering modifier is the whole bonus.

### HullReinforcement

> **HullReinforcement**: `double`

The hull hit points the package adds.

### Resistances

> **Resistances**: [`DamageTypeValues`](../wiki/DotNet.Ships.Record.DamageTypeValues)`?`

The package's own resistances, as fractions.
