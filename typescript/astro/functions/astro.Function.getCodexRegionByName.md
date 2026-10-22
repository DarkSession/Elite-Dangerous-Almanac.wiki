[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / getCodexRegionByName

# Function: getCodexRegionByName()

> **getCodexRegionByName**(`name`): [`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

Defined in: [src/astro/codex-region.ts:171](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/astro/codex-region.ts#L171)

Look up a region by name (case-insensitive).

## Parameters

### name

`string`

The region name, e.g. `"Inner Orion Spur"`. Matching ignores case
and surrounding whitespace.

## Returns

[`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

The [CodexRegion](../wiki/astro.Interface.CodexRegion), or `null` if no region has that name.

## Throws

If `name` is present and not a string. A nullish
`name` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getCodexRegionByName } from '@elite-dangerous-almanac/core/astro/codex-region';

getCodexRegionByName('the void')?.id; // -> 42
```
