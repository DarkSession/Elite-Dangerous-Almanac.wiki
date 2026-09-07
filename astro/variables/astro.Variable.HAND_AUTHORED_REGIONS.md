[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / HAND\_AUTHORED\_REGIONS

# Variable: HAND\_AUTHORED\_REGIONS

> `const` **HAND\_AUTHORED\_REGIONS**: readonly [`HandAuthoredRegion`](../wiki/astro.Interface.HandAuthoredRegion)[]

Defined in: [src/astro/hand-authored-regions.ts:84](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/astro/hand-authored-regions.ts#L84)

All hand-authored regions, sorted smallest-radius-first (overlap priority).

## Example

```ts
import { HAND_AUTHORED_REGIONS } from '@elite-dangerous-almanac/core/astro/hand-authored-regions';

HAND_AUTHORED_REGIONS[0]?.name;
```
