[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / getHandAuthoredRegionOrigin

# Function: getHandAuthoredRegionOrigin()

> **getHandAuthoredRegionOrigin**(`name`): [`NamingRegionOrigin`](../wiki/astro.Interface.NamingRegionOrigin) \| `null`

Defined in: [src/astro/naming-region-origins.ts:83](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/astro/naming-region-origins.ts#L83)

Look up a hand-authored named region's catalogued origin.

## Parameters

### name

`string`

A named region in any casing, with optional surrounding whitespace.

## Returns

[`NamingRegionOrigin`](../wiki/astro.Interface.NamingRegionOrigin) \| `null`

Its canonical origin record, or `null` when it is not catalogued.

## Throws

If `name` is present and not a string. A nullish
`name` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getHandAuthoredRegionOrigin } from '@elite-dangerous-almanac/core/astro/naming-region-origins';

getHandAuthoredRegionOrigin('  PLEIADES SECTOR ')?.name; // -> 'Pleiades Sector'
getHandAuthoredRegionOrigin('Synuefe');                  // -> null
```
