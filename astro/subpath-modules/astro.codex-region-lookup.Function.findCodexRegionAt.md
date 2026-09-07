[@elite-dangerous-almanac/core](../wiki/modules) / [astro/codex-region-lookup](../wiki/astro.codex-region-lookup) / findCodexRegionAt

# Function: findCodexRegionAt()

> **findCodexRegionAt**(`point`): [`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

Defined in: [src/astro/codex-region-lookup.ts:208](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/astro/codex-region-lookup.ts#L208)

Find the galactic region at a point on the galactic plane.

This is the region the game records a codex discovery against, and the region
name shown when jumping *into* a system.

## Parameters

### point

[`CodexRegionPoint`](../wiki/astro.codex-region-lookup.Interface.CodexRegionPoint)

Galactic position, in light-years. Only `x` and `z` are read — the
vertical `y` is accepted but ignored, because the region map is a flat X/Z projection.

## Returns

[`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

The [CodexRegion](../wiki/astro.Interface.CodexRegion) containing the point, or `null` if the point
lies outside the mapped region grid.

## Example

```ts
import { findCodexRegionAt } from '@elite-dangerous-almanac/core/astro/codex-region-lookup';

findCodexRegionAt({ x: 0, z: 0 })?.name;      // -> 'Inner Orion Spur' (near Sol)
findCodexRegionAt({ x: 0, z: 25900 })?.name;  // -> 'Galactic Centre'

// A full position works as it comes — no need to strip the `y` first:
findCodexRegionAt({ x: 0, y: 0, z: 0 })?.name; // -> 'Inner Orion Spur'
```
