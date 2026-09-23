[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / rocheLimitsForDensity

# Function: rocheLimitsForDensity()

> **rocheLimitsForDensity**(`primary`, `satelliteDensityKgM3`): [`RocheLimits`](../wiki/astro.Interface.RocheLimits) \| `null`

Defined in: [src/astro/body-physics.ts:175](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/astro/body-physics.ts#L175)

Roche limits around a primary for a satellite of a stated density.

## Parameters

### primary

[`BodyProperties`](../wiki/astro.Interface.BodyProperties)

The body being orbited. Needs a mass and a
[Radius](../wiki/astro.Interface.BodyProperties#radius).

### satelliteDensityKgM3

`number`

The orbiting material's density in kg/m³.

## Returns

[`RocheLimits`](../wiki/astro.Interface.RocheLimits) \| `null`

Both limits in metres from the primary's centre, or `null` when the primary's
own density cannot be computed.

## Remarks

Use this when the satellite's density is assumed rather than measured — ring material,
for instance, whose density comes from its class rather than from a mass and a radius
(`ringRocheLimits` in `./body-rings` is this function with that density filled in).
When the satellite is a scanned body with a mass and a radius of its own, prefer
[rocheLimits](../wiki/astro.Function.rocheLimits), which reads the density off it.

## Throws

If `primary` is not an object.

## Throws

If `satelliteDensityKgM3` is not a finite positive number — an
assumed density is the caller's own figure, so a bad one is a mistake rather than a
missing scan field.

## Example

```ts
import { rocheLimitsForDensity } from '@elite-dangerous-almanac/core/astro/body-physics';

// Icy particles (1000 kg/m³) around an Earth-density primary.
const limits = rocheLimitsForDensity({ MassEM: 1, Radius: 6_371_000 }, 1000);
limits?.rigid; // -> 14181242.2…
limits?.fluid; // -> 27642167.3…
```
