[@elite-dangerous-almanac/core](../wiki/modules) / [galaxy-map](../wiki/galaxy-map) / getGalaxyMapMarker

# Function: getGalaxyMapMarker()

> **getGalaxyMapMarker**(`symbol`): [`GalaxyMapMarker`](../wiki/galaxy-map.Interface.GalaxyMapMarker) \| `null`

Defined in: [src/galaxy-map/markers.ts:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/galaxy-map/markers.ts#L86)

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
