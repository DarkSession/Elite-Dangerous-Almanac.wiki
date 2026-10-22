[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / getCodexRegion

# Function: getCodexRegion()

> **getCodexRegion**(`id`): [`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

Defined in: [src/astro/codex-region.ts:152](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/astro/codex-region.ts#L152)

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
