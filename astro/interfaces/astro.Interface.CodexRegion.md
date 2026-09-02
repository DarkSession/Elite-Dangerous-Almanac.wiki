[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / CodexRegion

# Interface: CodexRegion

Defined in: [src/astro/codex-region.ts:89](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ec0bee370c5111701cd5085042aced508288ba47/typescript/src/astro/codex-region.ts#L89)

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

Defined in: [src/astro/codex-region.ts:103](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ec0bee370c5111701cd5085042aced508288ba47/typescript/src/astro/codex-region.ts#L103)

Approximate footprint area on the galactic plane, in square light-years.

***

### bounds

> `readonly` **bounds**: [`CodexRegionBounds`](../wiki/astro.Interface.CodexRegionBounds)

Defined in: [src/astro/codex-region.ts:105](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ec0bee370c5111701cd5085042aced508288ba47/typescript/src/astro/codex-region.ts#L105)

Axis-aligned bounds on the galactic plane, in light-years.

***

### cellCount

> `readonly` **cellCount**: `number`

Defined in: [src/astro/codex-region.ts:101](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ec0bee370c5111701cd5085042aced508288ba47/typescript/src/astro/codex-region.ts#L101)

Number of grid cells the region occupies (each cell ≈49.35 ly square).

***

### centroid

> `readonly` **centroid**: [`GalacticPlanePosition`](../wiki/astro.Interface.GalacticPlanePosition)

Defined in: [src/astro/codex-region.ts:107](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ec0bee370c5111701cd5085042aced508288ba47/typescript/src/astro/codex-region.ts#L107)

Cell-weighted centroid on the galactic plane, in light-years.

***

### grayscale

> `readonly` **grayscale**: `number`

Defined in: [src/astro/codex-region.ts:99](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ec0bee370c5111701cd5085042aced508288ba47/typescript/src/astro/codex-region.ts#L99)

Grayscale value this region has in the upstream `RegionMap.png`
(`0xA8` for region 1, decreasing by 4 per id). Useful when cross-referencing
the source image.

***

### id

> `readonly` **id**: `number`

Defined in: [src/astro/codex-region.ts:91](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ec0bee370c5111701cd5085042aced508288ba47/typescript/src/astro/codex-region.ts#L91)

Region id, 1–42. Stable across releases; matches the codex region ordering.

***

### name

> `readonly` **name**: `string`

Defined in: [src/astro/codex-region.ts:93](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ec0bee370c5111701cd5085042aced508288ba47/typescript/src/astro/codex-region.ts#L93)

Human-readable region name, e.g. `"Inner Orion Spur"`.
