[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ProjectileRangeBoundaries

# Record: ProjectileRangeBoundaries

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs:234](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/ModuleIdentity.cs#L234)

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
