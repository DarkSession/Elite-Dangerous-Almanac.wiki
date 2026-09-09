[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / getCodexRegion

# Function: getCodexRegion()

> **getCodexRegion**(`id`): [`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

Defined in: [src/astro/codex-region.ts:148](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/astro/codex-region.ts#L148)

Look up a region by its id.

## Parameters

### id

`number`

Region id, 1–42.

## Returns

[`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

The [CodexRegion](../wiki/astro.Interface.CodexRegion), or `null` if `id` is `0` (outside the map)
or otherwise unknown.

## Example

```ts
import { getCodexRegion } from '@elite-dangerous-almanac/core/astro/codex-region';

getCodexRegion(18)?.name; // -> 'Inner Orion Spur'
```
