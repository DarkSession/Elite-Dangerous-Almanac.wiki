[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / FittedWeaponMetrics

# Record: FittedWeaponMetrics

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:131](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L131)

One fitted weapon and what it does.

## Constructors

### new FittedWeaponMetrics()

> **new FittedWeaponMetrics**(`Slot`, `Symbol`, `Name`, `Enabled`, `Metrics`, `Ammunition`)

#### Parameters

##### Slot

`string`

The hardpoint's mount key.

##### Symbol

`string`

The weapon's identity.

##### Name

`string`

The weapon's display name.

##### Enabled

`bool`

Whether the weapon is switched on. A switched-off one joins no total.

##### Metrics

[`WeaponMetrics`](../wiki/DotNet.Ships.Record.WeaponMetrics)

What this weapon does per second, post-engineering.

##### Ammunition

[`AmmunitionCapacity`](../wiki/DotNet.Ships.Record.AmmunitionCapacity)`?`

What it holds when fully rearmed, post-engineering, or `null` for a laser, which carries none. It is a capacity rather than a rearm state.

## Properties

### Ammunition

> **Ammunition**: [`AmmunitionCapacity`](../wiki/DotNet.Ships.Record.AmmunitionCapacity)`?`

What it holds when fully rearmed, post-engineering, or `null` for a laser, which carries none. It is a capacity rather than a rearm state.

### ArmourPiercing

> **ArmourPiercing**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:152](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L152)

The armour-piercing rating, where it is known.

### Enabled

> **Enabled**: `bool`

Whether the weapon is switched on. A switched-off one joins no total.

### FalloffRange

> **FalloffRange**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:143](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L143)

Where the damage starts to fall off, in metres, where the weapon states it.

### MaximumRange

> **MaximumRange**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:140](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L140)

The effective range in metres, where the fitted weapon states one.

### Metrics

> **Metrics**: [`WeaponMetrics`](../wiki/DotNet.Ships.Record.WeaponMetrics)

What this weapon does per second, post-engineering.

### Name

> **Name**: `string`

The weapon's display name.

### ProjectileRange

> **ProjectileRange**: [`ProjectileRangeBoundaries`](../wiki/DotNet.Ships.Record.ProjectileRangeBoundaries)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:149](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L149)

The exact projectile boundaries, where they are known. These are not effective distances, and stay separate from the range and the falloff.

### Slot

> **Slot**: `string`

The hardpoint's mount key.

### Symbol

> **Symbol**: `string`

The weapon's identity.
