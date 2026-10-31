[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / HandAuthoredSphere

# Interface: HandAuthoredSphere

Defined in: [src/astro/hand-authored-regions.ts:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/astro/hand-authored-regions.ts#L41)

One sphere of a hand-authored region (centre and radius in light-years).

## Example

```ts
import type { HandAuthoredSphere } from '@elite-dangerous-almanac/core/astro/hand-authored-regions';

const sphere: HandAuthoredSphere = { cx: -80.6, cy: -146.7, cz: -343.3, r: 100 };
```

## Properties

### cx

> `readonly` **cx**: `number`

Defined in: [src/astro/hand-authored-regions.ts:43](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/astro/hand-authored-regions.ts#L43)

Sphere centre X in light-years (Sol at origin).

***

### cy

> `readonly` **cy**: `number`

Defined in: [src/astro/hand-authored-regions.ts:45](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/astro/hand-authored-regions.ts#L45)

Sphere centre Y in light-years.

***

### cz

> `readonly` **cz**: `number`

Defined in: [src/astro/hand-authored-regions.ts:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/astro/hand-authored-regions.ts#L47)

Sphere centre Z in light-years.

***

### r

> `readonly` **r**: `number`

Defined in: [src/astro/hand-authored-regions.ts:49](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/astro/hand-authored-regions.ts#L49)

Sphere radius in light-years.
