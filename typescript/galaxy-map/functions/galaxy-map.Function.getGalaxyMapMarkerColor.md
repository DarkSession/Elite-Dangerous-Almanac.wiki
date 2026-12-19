[@elite-dangerous-almanac/core](../wiki/modules) / [galaxy-map](../wiki/galaxy-map) / getGalaxyMapMarkerColor

# Function: getGalaxyMapMarkerColor()

> **getGalaxyMapMarkerColor**(`symbol`): `string` \| `null`

Defined in: [src/galaxy-map/markers.ts:106](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/galaxy-map/markers.ts#L106)

The colour a marker's glyph is drawn in.

## Parameters

### symbol

`string`

A marker symbol in any casing, with optional surrounding
whitespace.

## Returns

`string` \| `null`

The `#RRGGBB` colour, or `null` when no marker carries that symbol.

## Throws

If `symbol` is present and not a string. A nullish `symbol`
is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getGalaxyMapMarkerColor } from '@elite-dangerous-almanac/core/galaxy-map/markers';

getGalaxyMapMarkerColor('titan');   // -> '#FF0000'
getGalaxyMapMarkerColor('mission'); // -> '#005DFF'
```
