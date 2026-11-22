[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / DamageType

# Enumeration: DamageType

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs:14](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs#L14)

One of the four damage types a build carries a resistance to.

## Remarks

This is the defensive set: what a shield or a hull resists. Absolute damage is absent because nothing resists it. A weapon's output is broken down over a different set, [`DamageDistribution`](../wiki/DotNet.Ships.Record.DamageDistribution), which shares these four names but also carries absolute, anti-xeno and unclassified shares. The two are not interchangeable.

## Enumeration Members

### Kinetic

> **Kinetic**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs:17](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs#L17)

Kinetic damage.

### Thermal

> **Thermal**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs:20](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs#L20)

Thermal damage.

### Explosive

> **Explosive**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs:23](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs#L23)

Explosive damage.

### Caustic

> **Caustic**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs:26](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs#L26)

Caustic damage.
