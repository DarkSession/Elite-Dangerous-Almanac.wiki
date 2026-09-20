[@elite-dangerous-almanac/core](../wiki/modules) / [galaxy-map](../wiki/galaxy-map) / getGalaxyMapMarkerColor

# Function: getGalaxyMapMarkerColor()

> **getGalaxyMapMarkerColor**(`symbol`): `string` \| `null`

Defined in: [src/galaxy-map/markers.ts:105](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/typescript/src/galaxy-map/markers.ts#L105)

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
