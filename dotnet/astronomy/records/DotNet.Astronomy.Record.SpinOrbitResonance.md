[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / SpinOrbitResonance

# Record: SpinOrbitResonance

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs:40](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyOrbit.cs#L40)

How a body's turning and its orbit keep step.

## Remarks

One turn to one orbit is a tidally locked body, which keeps one face towards what it orbits. Three turns to two orbits is what Mercury does around the Sun.

## Constructors

### new SpinOrbitResonance()

> **new SpinOrbitResonance**(`Rotations`, `Orbits`)

#### Parameters

##### Rotations

`int`

The turns the body makes.

##### Orbits

`int`

The orbits it makes in the same time.

## Properties

### Orbits

> **Orbits**: `int`

The orbits it makes in the same time.

### Rotations

> **Rotations**: `int`

The turns the body makes.
