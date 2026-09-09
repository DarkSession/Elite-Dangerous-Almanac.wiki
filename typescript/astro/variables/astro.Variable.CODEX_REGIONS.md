[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / CODEX\_REGIONS

# Variable: CODEX\_REGIONS

> `const` **CODEX\_REGIONS**: readonly [`CodexRegion`](../wiki/astro.Interface.CodexRegion)[]

Defined in: [src/astro/codex-region.ts:125](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/astro/codex-region.ts#L125)

All 42 galactic regions, ordered by id (index `i` holds region id `i + 1`).

## Remarks

This loads only `galactic-regions.jsonc` (region metadata); the lookup cell grid
lives in a separate module, so importing this never bundles it.

## Example

```ts
import { CODEX_REGIONS } from '@elite-dangerous-almanac/core/astro/codex-region';

CODEX_REGIONS.length; // -> 42
CODEX_REGIONS[0]?.name; // -> 'Galactic Centre'
```
