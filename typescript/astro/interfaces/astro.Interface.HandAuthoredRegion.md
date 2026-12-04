[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / HandAuthoredRegion

# Interface: HandAuthoredRegion

Defined in: [src/astro/hand-authored-regions.ts:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/hand-authored-regions.ts#L67)

A hand-authored named sector: its canonical name and the spheres it occupies.

## Remarks

Whether the region needs a permit is not stored here — some of these regions are
permit-locked, and `isPermitLockedRegionName` in `./permit-locks` is the single
place that knows which. Pass [HandAuthoredRegion.name](#name) to it.

## Example

```ts
import { HAND_AUTHORED_REGIONS } from '@elite-dangerous-almanac/core/astro/hand-authored-regions';

const pleiades = HAND_AUTHORED_REGIONS.find((region) => region.name === 'Pleiades Sector');
```

## Properties

### name

> `readonly` **name**: `string`

Defined in: [src/astro/hand-authored-regions.ts:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/hand-authored-regions.ts#L69)

Canonically-cased region name, e.g. `Pleiades Sector`.

***

### spheres

> `readonly` **spheres**: readonly [`HandAuthoredSphere`](../wiki/astro.Interface.HandAuthoredSphere)[]

Defined in: [src/astro/hand-authored-regions.ts:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/astro/hand-authored-regions.ts#L71)

The spheres whose union defines the region's volume.
