[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / spinOrbitResonance

# Function: spinOrbitResonance()

> **spinOrbitResonance**(`body`): [`SpinOrbitResonance`](../wiki/astro.Interface.SpinOrbitResonance) \| `null`

Defined in: [src/astro/body-orbit.ts:175](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/body-orbit.ts#L175)

The simple whole-number resonance between a body's spin and its orbit, when there is one.

## Parameters

### body

[`BodyProperties`](../wiki/astro.Interface.BodyProperties)

The body. Needs [RotationPeriod](../wiki/astro.Interface.BodyProperties#rotationperiod) and
[OrbitalPeriod](../wiki/astro.Interface.BodyProperties#orbitalperiod). Both are seconds, and only their
ratio matters.

## Returns

[`SpinOrbitResonance`](../wiki/astro.Interface.SpinOrbitResonance) \| `null`

The resonance, or `null` when either period is missing or the ratio is not
close to any simple one — most bodies are in no resonance at all.

## Remarks

A body in a spin-orbit resonance turns a whole number of times for a whole number of
orbits. `1:1` is tidal locking — one face kept to the primary, which the scan also
reports as [TidalLock](../wiki/astro.Interface.BodyProperties#tidallock) — and `3:2` is the next most
common, the resonance Mercury sits in.

Both terms are searched up to 5, and a ratio counts as a resonance when it lands within
1% of it. A retrograde rotation is written as a negative period; the resonance is a
ratio of magnitudes, so a retrograde tidally-locked body still reads `1:1`.

## Throws

If `body` is not an object.

## Example

```ts
import { spinOrbitResonance } from '@elite-dangerous-almanac/core/astro/body-orbit';

// One rotation per orbit: tidally locked.
spinOrbitResonance({ RotationPeriod: 86400, OrbitalPeriod: 86400 }); // -> { rotations: 1, orbits: 1 }

// Mercury: three rotations every two orbits.
spinOrbitResonance({ RotationPeriod: 5067360, OrbitalPeriod: 7600544 }); // -> { rotations: 3, orbits: 2 }

spinOrbitResonance({ RotationPeriod: 86400, OrbitalPeriod: 271828 }); // -> null
```
