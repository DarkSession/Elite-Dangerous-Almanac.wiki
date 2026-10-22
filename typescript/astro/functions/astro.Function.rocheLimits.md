[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / rocheLimits

# Function: rocheLimits()

> **rocheLimits**(`satellite`, `primary`): [`RocheLimits`](../wiki/astro.Interface.RocheLimits) \| `null`

Defined in: [src/astro/body-physics.ts:224](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/astro/body-physics.ts#L224)

Roche limits around a primary for one scanned satellite.

## Parameters

### satellite

[`BodyProperties`](../wiki/astro.Interface.BodyProperties)

The orbiting body. Needs a mass and a
[Radius](../wiki/astro.Interface.BodyProperties#radius), from which its density is taken.

### primary

[`BodyProperties`](../wiki/astro.Interface.BodyProperties)

The body being orbited. Needs the same.

## Returns

[`RocheLimits`](../wiki/astro.Interface.RocheLimits) \| `null`

Both limits in metres from the primary's centre, or `null` when either body's
density cannot be computed.

## Remarks

Compare them against the satellite's **periapsis**, not its semi-major axis: a breach is
set by closest approach, so an eccentric moon can dip inside the rigid limit while its
mean distance looks safe. `orbitExtents` in `./body-orbit` gives that periapsis.

## Throws

If either argument is not an object.

## Example

```ts
import { rocheLimits } from '@elite-dangerous-almanac/core/astro/body-physics';
import { orbitExtents } from '@elite-dangerous-almanac/core/astro/body-orbit';

const moon = { MassEM: 0.0123, Radius: 1_737_400, SemiMajorAxis: 3.844e8, Eccentricity: 0.0549 };
const earth = { MassEM: 1, Radius: 6_371_000 };

const limits = rocheLimits(moon, earth);
const closest = orbitExtents(moon)?.periapsis ?? 0;

closest < (limits?.rigid ?? 0); // -> false
```
