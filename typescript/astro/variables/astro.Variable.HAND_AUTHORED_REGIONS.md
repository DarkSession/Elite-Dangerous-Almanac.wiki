[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / HAND\_AUTHORED\_REGIONS

# Variable: HAND\_AUTHORED\_REGIONS

> `const` **HAND\_AUTHORED\_REGIONS**: readonly [`HandAuthoredRegion`](../wiki/astro.Interface.HandAuthoredRegion)[]

Defined in: [src/astro/hand-authored-regions.ts:84](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/astro/hand-authored-regions.ts#L84)

All hand-authored regions, sorted smallest-radius-first (overlap priority).

## Example

```ts
import { HAND_AUTHORED_REGIONS } from '@elite-dangerous-almanac/core/astro/hand-authored-regions';

HAND_AUTHORED_REGIONS[0]?.name;
```
