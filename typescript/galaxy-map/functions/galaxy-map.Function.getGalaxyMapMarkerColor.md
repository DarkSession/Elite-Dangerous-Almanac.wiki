[@elite-dangerous-almanac/core](../wiki/modules) / [galaxy-map](../wiki/galaxy-map) / getGalaxyMapMarkerColor

# Function: getGalaxyMapMarkerColor()

> **getGalaxyMapMarkerColor**(`symbol`): `string` \| `null`

Defined in: [src/galaxy-map/markers.ts:106](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/galaxy-map/markers.ts#L106)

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
