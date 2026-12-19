[@elite-dangerous-almanac/core](../wiki/modules) / [astro/codex-region-lookup](../wiki/astro.codex-region-lookup) / BoxelCodexRegionLookup

# Interface: BoxelCodexRegionLookup

Defined in: [src/astro/codex-region-lookup.ts:162](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/astro/codex-region-lookup.ts#L162)

A system's boxel `0/0/0` corner (galactic coordinates, in light-years) and the
region it falls in.

## Example

```ts
import { findCodexRegionForBoxel } from '@elite-dangerous-almanac/core/astro/codex-region-lookup';
import type { BoxelCodexRegionLookup } from '@elite-dangerous-almanac/core/astro/codex-region-lookup';

const result: BoxelCodexRegionLookup = findCodexRegionForBoxel(3309179996515n);
```

## Properties

### region

> `readonly` **region**: [`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

Defined in: [src/astro/codex-region-lookup.ts:170](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/astro/codex-region-lookup.ts#L170)

The region at the boxel corner, or `null` if it lies outside the mapped grid.

***

### x

> `readonly` **x**: `number`

Defined in: [src/astro/codex-region-lookup.ts:164](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/astro/codex-region-lookup.ts#L164)

Galactic X of the boxel corner, in light-years.

***

### y

> `readonly` **y**: `number`

Defined in: [src/astro/codex-region-lookup.ts:166](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/astro/codex-region-lookup.ts#L166)

Galactic Y of the boxel corner, in light-years.

***

### z

> `readonly` **z**: `number`

Defined in: [src/astro/codex-region-lookup.ts:168](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/astro/codex-region-lookup.ts#L168)

Galactic Z of the boxel corner, in light-years.
