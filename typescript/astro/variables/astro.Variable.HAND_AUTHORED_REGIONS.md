[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / HAND\_AUTHORED\_REGIONS

# Variable: HAND\_AUTHORED\_REGIONS

> `const` **HAND\_AUTHORED\_REGIONS**: readonly [`HandAuthoredRegion`](../wiki/astro.Interface.HandAuthoredRegion)[]

Defined in: [src/astro/hand-authored-regions.ts:84](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/astro/hand-authored-regions.ts#L84)

All hand-authored regions, sorted smallest-radius-first (overlap priority).

## Example

```ts
import { HAND_AUTHORED_REGIONS } from '@elite-dangerous-almanac/core/astro/hand-authored-regions';

HAND_AUTHORED_REGIONS[0]?.name;
```
