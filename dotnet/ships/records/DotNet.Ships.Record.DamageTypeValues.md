[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / DamageTypeValues

# Record: DamageTypeValues

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs:40](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs#L40)

One figure per damage type, whatever the figure happens to be.

## Remarks

It carries a resistance, a pool of effective hit points, or a share of incoming damage. The unit is the one the member that carries it documents. As a set of resistances each figure is the fraction of that damage type removed, so 0.4 is forty percent resisted and a negative figure is a weakness.

## Constructors

### new DamageTypeValues()

> **new DamageTypeValues**(`Kinetic?`, `Thermal?`, `Explosive?`, `Caustic?`)

#### Parameters

##### Kinetic

`double` = `0`

The kinetic figure.

##### Thermal

`double` = `0`

The thermal figure.

##### Explosive

`double` = `0`

The explosive figure.

##### Caustic

`double` = `0`

The caustic figure.

## Fields

### None

> `static` `readonly` **None**: [`DamageTypeValues`](../wiki/DotNet.Ships.Record.DamageTypeValues)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs#L47)

No figure at all for any damage type.

## Properties

### Caustic

> **Caustic**: `double`

The caustic figure.

### Explosive

> **Explosive**: `double`

The explosive figure.

### Kinetic

> **Kinetic**: `double`

The kinetic figure.

### Thermal

> **Thermal**: `double`

The thermal figure.

## Indexers

### this[]

> **this**\[[`DamageType`](../wiki/DotNet.Ships.Enumeration.DamageType) `type`\]: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs:53](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/Resistances.cs#L53)

The figure for one damage type.

#### Parameters

##### type

[`DamageType`](../wiki/DotNet.Ships.Enumeration.DamageType)

The damage type to read.

#### Exceptions

`ArgumentOutOfRangeException`

`type` is not a member.
