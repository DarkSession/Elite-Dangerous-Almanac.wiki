[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ProjectileRangeBoundaries

# Record: ProjectileRangeBoundaries

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:234](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L234)

In-game projectile boundary parameters that are not effective weapon ranges.

## Remarks

The values are boundary parameters at or above zero. They are deliberately not stated in metres and must not reach a range-attenuation calculation: a projectile's reach depends on behaviour these two numbers do not represent.

## Constructors

### new ProjectileRangeBoundaries()

> **new ProjectileRangeBoundaries**(`FalloffBoundary`, `MaximumBoundary?`)

#### Parameters

##### FalloffBoundary

`double`

The falloff boundary parameter observed in-game.

##### MaximumBoundary

`double?` = `null`

The maximum boundary parameter observed in-game, when present.

## Properties

### FalloffBoundary

> **FalloffBoundary**: `double`

The falloff boundary parameter observed in-game.

### MaximumBoundary

> **MaximumBoundary**: `double?`

The maximum boundary parameter observed in-game, when present.
