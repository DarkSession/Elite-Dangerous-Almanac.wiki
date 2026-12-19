[@elite-dangerous-almanac/core](../wiki/modules) / [galaxy-map](../wiki/galaxy-map) / GALAXY\_MAP\_MARKERS

# Variable: GALAXY\_MAP\_MARKERS

> `const` **GALAXY\_MAP\_MARKERS**: readonly [`GalaxyMapMarker`](../wiki/galaxy-map.Interface.GalaxyMapMarker)[]

Defined in: [src/galaxy-map/markers.ts:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/galaxy-map/markers.ts#L63)

Every galaxy-map marker, sorted by [GalaxyMapMarker.symbol](../wiki/galaxy-map.Interface.GalaxyMapMarker#symbol).

## Remarks

The array and its records are frozen at runtime. Importing this catalogue costs
about 2 KiB minified, so it carries no per-marker split.

## Example

```ts
import { GALAXY_MAP_MARKERS } from '@elite-dangerous-almanac/core/galaxy-map/markers';

GALAXY_MAP_MARKERS[0]; // -> { symbol: 'bookmark', color: '#FF2800', frameColor: '#FF2800' }
```
