[@elite-dangerous-almanac/core](../wiki/modules) / [astro/codex-region-lookup](../wiki/astro.codex-region-lookup) / CodexRegionPoint

# Interface: CodexRegionPoint

Defined in: [src/astro/codex-region-lookup.ts:142](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/astro/codex-region-lookup.ts#L142)

A point to resolve a region at: a [GalacticPlanePosition](../wiki/astro.Interface.GalacticPlanePosition), or a full
[GalacticPosition](../wiki/astro.Interface.GalacticPosition) — from the journal, EDSM, Spansh or
`ProceduralSystem.position`
— passed straight through, whether it comes from a variable or is written out inline.

## Example

```ts
import { findCodexRegionAt } from '@elite-dangerous-almanac/core/astro/codex-region-lookup';

findCodexRegionAt({ x: 0, z: 0 });        // the plane position the map is indexed by
findCodexRegionAt({ x: 0, y: 0, z: 0 });  // a full position, `y` and all
```

## Extends

- [`GalacticPlanePosition`](../wiki/astro.Interface.GalacticPlanePosition)

## Properties

### x

> `readonly` **x**: `number`

Defined in: [src/astro/codex-region.ts:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/astro/codex-region.ts#L41)

Galactic X coordinate, in light-years.

#### Inherited from

[`GalacticPlanePosition`](../wiki/astro.Interface.GalacticPlanePosition).[`x`](../wiki/astro.Interface.GalacticPlanePosition#x)

***

### y?

> `readonly` `optional` **y?**: `number`

Defined in: [src/astro/codex-region-lookup.ts:147](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/astro/codex-region-lookup.ts#L147)

Galactic Y, in light-years. Accepted and ignored: the region map is a flat X/Z
projection, so a region has no vertical extent to test against.

***

### z

> `readonly` **z**: `number`

Defined in: [src/astro/codex-region.ts:43](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/astro/codex-region.ts#L43)

Galactic Z coordinate, in light-years.

#### Inherited from

[`GalacticPlanePosition`](../wiki/astro.Interface.GalacticPlanePosition).[`z`](../wiki/astro.Interface.GalacticPlanePosition#z)
