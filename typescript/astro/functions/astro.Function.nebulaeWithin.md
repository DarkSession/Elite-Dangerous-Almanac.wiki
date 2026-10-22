[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / nebulaeWithin

# Function: nebulaeWithin()

> **nebulaeWithin**(`coords`, `nebulae`, `radiusLy`): [`NebulaWithDistance`](../wiki/astro.Interface.NebulaWithDistance)[]

Defined in: [src/astro/nebulae.ts:235](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/nebulae.ts#L235)

Every nebula within a radius of a point, nearest first.

## Parameters

### coords

[`GalacticPosition`](../wiki/astro.Interface.GalacticPosition)

The point to measure from, in light-years (Sol at origin).

### nebulae

readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

The catalogue to search (see [nearestNebulae](../wiki/astro.Function.nearestNebulae)).

### radiusLy

`number`

Search radius in light-years, inclusive of the boundary.
Negative radii yield an empty array.

## Returns

[`NebulaWithDistance`](../wiki/astro.Interface.NebulaWithDistance)[]

The matching nebulae sorted by ascending
[NebulaWithDistance.distanceLy](../wiki/astro.Interface.NebulaWithDistance#distancely). Ties keep catalogue order. The input array
is not modified.

## Example

```ts
import { nebulaeWithin } from '@elite-dangerous-almanac/core/astro/nebulae';
import { REAL_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-real';

// Real nebulae within 400 ly of Sol
nebulaeWithin({ x: 0, y: 0, z: 0 }, REAL_NEBULAE, 400).map((n) => n.name);
// -> [ 'Pleiades' ]
```
