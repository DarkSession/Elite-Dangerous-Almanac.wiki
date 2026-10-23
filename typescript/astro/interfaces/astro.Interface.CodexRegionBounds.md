[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / CodexRegionBounds

# Interface: CodexRegionBounds

Defined in: [src/astro/codex-region.ts:62](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/astro/codex-region.ts#L62)

Axis-aligned bounds of a region on the galactic plane, in light-years.

## Remarks

The region map is two-dimensional (X/Z only); the vertical Y axis is not encoded,
so regions have no Y extent here.

## Example

```ts
import type { CodexRegionBounds } from '@elite-dangerous-almanac/core/astro/codex-region';

const bounds: CodexRegionBounds = {
  minX: -100, maxX: 100, minZ: -200, maxZ: 200,
};
```

## Properties

### maxX

> `readonly` **maxX**: `number`

Defined in: [src/astro/codex-region.ts:66](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/astro/codex-region.ts#L66)

Maximum galactic X, in light-years.

***

### maxZ

> `readonly` **maxZ**: `number`

Defined in: [src/astro/codex-region.ts:70](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/astro/codex-region.ts#L70)

Maximum galactic Z, in light-years.

***

### minX

> `readonly` **minX**: `number`

Defined in: [src/astro/codex-region.ts:64](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/astro/codex-region.ts#L64)

Minimum galactic X, in light-years.

***

### minZ

> `readonly` **minZ**: `number`

Defined in: [src/astro/codex-region.ts:68](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/astro/codex-region.ts#L68)

Minimum galactic Z, in light-years.
