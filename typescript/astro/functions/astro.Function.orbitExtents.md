[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / orbitExtents

# Function: orbitExtents()

> **orbitExtents**(`body`): [`OrbitExtents`](../wiki/astro.Interface.OrbitExtents) \| `null`

Defined in: [src/astro/body-orbit.ts:100](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/astro/body-orbit.ts#L100)

Where a body's orbit actually reaches, from the mean distance and eccentricity the scan
wrote.

## Parameters

### body

[`BodyProperties`](../wiki/astro.Interface.BodyProperties)

The body. Needs [SemiMajorAxis](../wiki/astro.Interface.BodyProperties#semimajoraxis);
[Eccentricity](../wiki/astro.Interface.BodyProperties#eccentricity) is taken as `0` when absent, which is
what a circular orbit means.

## Returns

[`OrbitExtents`](../wiki/astro.Interface.OrbitExtents) \| `null`

The extents in metres, or `null` when the body has no usable semi-major axis —
a single-star system's primary star, which orbits nothing, among them.

## Remarks

[SemiMajorAxis](../wiki/astro.Interface.BodyProperties#semimajoraxis) is an average, and an eccentric
orbit spends none of its time there. Periapsis is the figure a Roche breach, a tidal
heating argument or a close-approach question turns on.

## Throws

If `body` is not an object.

## Example

```ts
import { orbitExtents } from '@elite-dangerous-almanac/core/astro/body-orbit';

orbitExtents({ SemiMajorAxis: 1e9, Eccentricity: 0.25 })?.periapsis; // -> 750000000

// No eccentricity written means a circle: both ends sit on the axis.
orbitExtents({ SemiMajorAxis: 1e9 })?.apoapsis; // -> 1000000000

orbitExtents({ MassEM: 1 }); // -> null
```
