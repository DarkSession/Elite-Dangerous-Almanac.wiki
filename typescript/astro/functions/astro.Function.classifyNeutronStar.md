[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / classifyNeutronStar

# Function: classifyNeutronStar()

> **classifyNeutronStar**(`body`): [`NeutronStarClass`](../wiki/astro.TypeAlias.NeutronStarClass) \| `null`

Defined in: [src/astro/star-physics.ts:350](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/astro/star-physics.ts#L350)

What kind of pulsar a neutron star's spin makes it.

## Parameters

### body

[`BodyProperties`](../wiki/astro.Interface.BodyProperties)

The star. Needs [StellarMass](../wiki/astro.Interface.BodyProperties#stellarmass),
[RotationPeriod](../wiki/astro.Interface.BodyProperties#rotationperiod) and
[AbsoluteMagnitude](../wiki/astro.Interface.BodyProperties#absolutemagnitude) — the magnitude only to
separate a magnetar from a pulsar at the slow end, but it is required throughout so the
answer never depends on which band the star happened to land in.

## Returns

[`NeutronStarClass`](../wiki/astro.TypeAlias.NeutronStarClass) \| `null`

The class, or `null` when any of the three is missing. This does not check
[StarType](../wiki/astro.Interface.BodyProperties#startype): hand it a neutron star, since the bands mean
nothing for anything else.

## Remarks

A neutron star is classed by how fast it turns, from a millisecond pulsar whipping round
a hundred times a second to a slow rotator barely turning at all. Rotation is a
magnitude here: the journal writes retrograde rotation as a negative
[RotationPeriod](../wiki/astro.Interface.BodyProperties#rotationperiod), and which way a pulsar spins does
not change what it is.

The scheme is Canonn's, not astronomy's — it exists to give the game's generated neutron
stars useful names, and the `anomalous-mass-` bands mark stars the game produced above
the theoretical mass ceiling.

## Throws

If `body` is not an object.

## Example

```ts
import { classifyNeutronStar } from '@elite-dangerous-almanac/core/astro/star-physics';

// Twenty turns a second.
classifyNeutronStar({ StellarMass: 1.5, RotationPeriod: 0.05, AbsoluteMagnitude: 12 });
// -> 'standard-pulsar'

// The same spin, but heavier than the TOV limit allows.
classifyNeutronStar({ StellarMass: 2.4, RotationPeriod: 0.05, AbsoluteMagnitude: 12 });
// -> 'anomalous-mass-pulsar'

// Half an hour per turn, and bright with it.
classifyNeutronStar({ StellarMass: 1.5, RotationPeriod: 1800, AbsoluteMagnitude: 8 });
// -> 'ultra-long-period-magnetar'
```
