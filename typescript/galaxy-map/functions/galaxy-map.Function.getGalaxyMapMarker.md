[@elite-dangerous-almanac/core](../wiki/modules) / [galaxy-map](../wiki/galaxy-map) / getGalaxyMapMarker

# Function: getGalaxyMapMarker()

> **getGalaxyMapMarker**(`symbol`): [`GalaxyMapMarker`](../wiki/galaxy-map.Interface.GalaxyMapMarker) \| `null`

Defined in: [src/galaxy-map/markers.ts:85](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/typescript/src/galaxy-map/markers.ts#L85)

Find a marker by its symbol.

## Parameters

### symbol

`string`

A marker symbol in any casing, with optional surrounding
whitespace.

## Returns

[`GalaxyMapMarker`](../wiki/galaxy-map.Interface.GalaxyMapMarker) \| `null`

The marker, or `null` when no marker carries that symbol.

## Throws

If `symbol` is present and not a string. A nullish `symbol`
is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getGalaxyMapMarker } from '@elite-dangerous-almanac/core/galaxy-map/markers';

getGalaxyMapMarker('front-line')?.color;      // -> '#9418FF'
getGalaxyMapMarker('front-line')?.frameColor; // -> '#4A00B5'
getGalaxyMapMarker('no-such-marker');         // -> null
```
