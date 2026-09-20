[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / Ammunition

# Class: Ammunition

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Ammunition.cs:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/Ammunition.cs#L48)

How many rounds a module holds when fully rearmed: the magazine, the reserve behind it, and the two together.

## Remarks

A journal reports what is loaded right now. This reports what the module can hold, which is a property of the build rather than of the moment it was captured.

It is not only weapons. Chaff, heat-sink and caustic-sink launchers, point defence, shield cell banks and maintenance units all carry a reserve, and are answered here on the same terms.

## Methods

### Capacity()

> `static` **Capacity**(`stats`): [`AmmunitionCapacity`](../wiki/DotNet.Ships.Record.AmmunitionCapacity)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Ammunition.cs:66](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/Ammunition.cs#L66)

What a module holds when fully rearmed.

#### Parameters

##### stats

[`ModuleStats`](../wiki/DotNet.Ships.Class.ModuleStats)

The module's stats. A catalogue record works as it comes, and a post-engineering record answers the capacity a build actually flies with.

#### Returns

[`AmmunitionCapacity`](../wiki/DotNet.Ships.Record.AmmunitionCapacity)`?`

The capacity, or `null` for a module that carries no ammunition at all: the lasers, which state neither figure because they draw from the weapons capacitor instead.

#### Remarks

The figures are reported as the stats give them. Where engineering is simulated, its calculator makes both figures whole: a clip rounds up to a whole burst and a reserve rounds to the nearest whole round. A journal states the engineered figures itself, so imported values pass through untouched.

#### Exceptions

`ArgumentNullException`

`stats` is `null`.

### Capacity()

> `static` **Capacity**(`module`): [`AmmunitionCapacity`](../wiki/DotNet.Ships.Record.AmmunitionCapacity)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Ammunition.cs:88](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/Ammunition.cs#L88)

What a module holds when fully rearmed.

#### Parameters

##### module

[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)

The module, post-engineering.

#### Returns

[`AmmunitionCapacity`](../wiki/DotNet.Ships.Record.AmmunitionCapacity)`?`

The capacity, or `null` for a module that carries no ammunition.

#### Exceptions

`ArgumentNullException`

`module` is `null`.

### Capacity()

> `static` **Capacity**(`weapon`): [`AmmunitionCapacity`](../wiki/DotNet.Ships.Record.AmmunitionCapacity)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Ammunition.cs:101](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/Ammunition.cs#L101)

What a fitted weapon holds when fully rearmed.

#### Parameters

##### weapon

[`WeaponStats`](../wiki/DotNet.Ships.Record.WeaponStats)

The weapon's resolved firing stats, post-engineering.

#### Returns

[`AmmunitionCapacity`](../wiki/DotNet.Ships.Record.AmmunitionCapacity)`?`

The capacity, or `null` for a weapon that carries no ammunition.

#### Exceptions

`ArgumentNullException`

`weapon` is `null`.
