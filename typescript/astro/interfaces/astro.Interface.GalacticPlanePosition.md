[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / GalacticPlanePosition

# Interface: GalacticPlanePosition

Defined in: [src/astro/codex-region.ts:39](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L39)

A 2-D point on the galactic plane (X east/west, Z toward/away from the core),
in light-years.

## Example

```ts
import type { GalacticPlanePosition } from '@elite-dangerous-almanac/core/astro/codex-region';

const point: GalacticPlanePosition = { x: 0, z: 0 };
```

## Extended by

- [`CodexRegionPoint`](../wiki/astro.codex-region-lookup.Interface.CodexRegionPoint)

## Properties

### x

> `readonly` **x**: `number`

Defined in: [src/astro/codex-region.ts:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L41)

Galactic X coordinate, in light-years.

***

### z

> `readonly` **z**: `number`

Defined in: [src/astro/codex-region.ts:43](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L43)

Galactic Z coordinate, in light-years.
