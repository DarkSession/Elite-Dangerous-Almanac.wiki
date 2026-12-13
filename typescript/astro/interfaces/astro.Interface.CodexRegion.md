[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / CodexRegion

# Interface: CodexRegion

Defined in: [src/astro/codex-region.ts:89](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L89)

A single Elite Dangerous galactic codex region.

## Remarks

Footprint fields ([CodexRegion.areaLy2](#arealy2), [CodexRegion.bounds](#bounds),
[CodexRegion.centroid](#centroid)) are approximations derived from the ≈49.35 ly
region grid, not survey-precise figures.

## Example

```ts
import { getCodexRegionByName } from '@elite-dangerous-almanac/core/astro/codex-region';
import type { CodexRegion } from '@elite-dangerous-almanac/core/astro/codex-region';

const innerOrionSpur: CodexRegion | null = getCodexRegionByName('Inner Orion Spur');
```

## Properties

### areaLy2

> `readonly` **areaLy2**: `number`

Defined in: [src/astro/codex-region.ts:107](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L107)

Approximate footprint area on the galactic plane, in square light-years.

***

### bounds

> `readonly` **bounds**: [`CodexRegionBounds`](../wiki/astro.Interface.CodexRegionBounds)

Defined in: [src/astro/codex-region.ts:109](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L109)

Axis-aligned bounds on the galactic plane, in light-years.

***

### cellCount

> `readonly` **cellCount**: `number`

Defined in: [src/astro/codex-region.ts:105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L105)

Number of grid cells the region occupies (each cell ≈49.35 ly square).

***

### centroid

> `readonly` **centroid**: [`GalacticPlanePosition`](../wiki/astro.Interface.GalacticPlanePosition)

Defined in: [src/astro/codex-region.ts:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L111)

Cell-weighted centroid on the galactic plane, in light-years.

***

### grayscale

> `readonly` **grayscale**: `number`

Defined in: [src/astro/codex-region.ts:103](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L103)

Grayscale value this region has in the upstream `RegionMap.png`
(`0xA8` for region 1, decreasing by 4 per id). Useful when cross-referencing
the source image.

***

### id

> `readonly` **id**: `number`

Defined in: [src/astro/codex-region.ts:91](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L91)

Region id, 1–42. Stable across releases; matches the codex region ordering.

***

### name

> `readonly` **name**: `string`

Defined in: [src/astro/codex-region.ts:97](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/astro/codex-region.ts#L97)

Human-readable region name, e.g. `"Inner Orion Spur"`. This is the canonical
English name. For a player's own language, pass the id to `getCodexRegionName`
in `i18n/codex-regions`, which reads a separate catalogue.
