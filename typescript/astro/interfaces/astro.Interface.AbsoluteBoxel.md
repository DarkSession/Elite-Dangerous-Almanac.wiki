[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / AbsoluteBoxel

# Interface: AbsoluteBoxel

Defined in: [src/astro/system-address.ts:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/astro/system-address.ts#L69)

A boxel's position on the per-size-class boxel grid, counted from the galaxy corner.

## Remarks

These are grid indices, not light-years: one step is one boxel edge, which depends on
the size class ([boxelEdgeLy](../wiki/astro.Function.boxelEdgeLy) from `./mass-code` converts).

## Example

```ts
import { decodeSystemAddress } from '@elite-dangerous-almanac/core/astro/system-address';
import type { AbsoluteBoxel } from '@elite-dangerous-almanac/core/astro/system-address';

const boxel: AbsoluteBoxel = decodeSystemAddress(3309179996515n).absoluteBoxel;
```

## Properties

### x

> `readonly` **x**: `number`

Defined in: [src/astro/system-address.ts:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/astro/system-address.ts#L71)

Boxel index along the galactic X axis.

***

### y

> `readonly` **y**: `number`

Defined in: [src/astro/system-address.ts:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/astro/system-address.ts#L73)

Boxel index along the galactic Y axis.

***

### z

> `readonly` **z**: `number`

Defined in: [src/astro/system-address.ts:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/astro/system-address.ts#L75)

Boxel index along the galactic Z axis.
