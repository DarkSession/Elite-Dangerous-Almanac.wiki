[@elite-dangerous-almanac/core](../wiki/modules) / [astro/codex-region-lookup](../wiki/astro.codex-region-lookup) / findCodexRegionForBoxel

# Function: findCodexRegionForBoxel()

> **findCodexRegionForBoxel**(`id64`): [`BoxelCodexRegionLookup`](../wiki/astro.codex-region-lookup.Interface.BoxelCodexRegionLookup)

Defined in: [src/astro/codex-region-lookup.ts:246](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/be5678fa767926bbae72af32e534fed4664c8dd4/typescript/src/astro/codex-region-lookup.ts#L246)

Find the galactic region of a system's boxel, from its system address (`id64`).

This is the region written to the player journal and shown on the codex main
page for the system. It is resolved from the `0/0/0` corner of the system's
boxel, which can differ from [findCodexRegionAt](../wiki/astro.codex-region-lookup.Function.findCodexRegionAt) of the system's exact
coordinates near a region border.

## Parameters

### id64

[`SystemAddressInput`](../wiki/astro.TypeAlias.SystemAddressInput)

The 64-bit system address, as a `bigint`, a normally parsed journal
`number`, or a decimal `string` (see [SystemAddressInput](../wiki/astro.TypeAlias.SystemAddressInput)).

## Returns

[`BoxelCodexRegionLookup`](../wiki/astro.codex-region-lookup.Interface.BoxelCodexRegionLookup)

The boxel corner coordinates — **galactic light-years, Sol at origin** —
and the region there. Those coordinates are also the closest this library gets to
a position for an `id64` alone: the corner of the system's boxel, so they are
accurate to one boxel edge ([boxelEdgeLy](../wiki/astro.Function.boxelEdgeLy) of the size class: 10 ly for mass
code `a`, 1280 ly for `h`).

## Throws

If `id64` is not a usable address representation.

## Throws

If the address is outside 64 bits.

## Example

```ts
import { findCodexRegionForBoxel } from '@elite-dangerous-almanac/core/astro/codex-region-lookup';

findCodexRegionForBoxel(5306097239922n).region?.name; // -> the codex region

// Approximate position from an id64 alone (boxel corner, in light-years):
const { x, y, z } = findCodexRegionForBoxel(3309179996515n);
({ x, y, z }); // -> { x: 735, y: -185, z: -105 }
```
