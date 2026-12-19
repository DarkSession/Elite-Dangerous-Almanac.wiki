[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / getCodexRegionByName

# Function: getCodexRegionByName()

> **getCodexRegionByName**(`name`): [`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

Defined in: [src/astro/codex-region.ts:171](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/astro/codex-region.ts#L171)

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
