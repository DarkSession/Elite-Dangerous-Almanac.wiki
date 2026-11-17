[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / getCodexRegion

# Function: getCodexRegion()

> **getCodexRegion**(`id`): [`CodexRegion`](../wiki/astro.Interface.CodexRegion) \| `null`

Defined in: [src/astro/codex-region.ts:152](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/astro/codex-region.ts#L152)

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
