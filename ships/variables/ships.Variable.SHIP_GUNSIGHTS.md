[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SHIP\_GUNSIGHTS

# Variable: SHIP\_GUNSIGHTS

> `const` **SHIP\_GUNSIGHTS**: [`ShipGunsightCatalogue`](../wiki/ships.TypeAlias.ShipGunsightCatalogue)

Defined in: [src/ships/gunsights.ts:73](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/ships/gunsights.ts#L73)

Fixed-weapon gunsights for every player-flyable hull, keyed by the hull symbols used
by [SHIPS](../wiki/ships.Variable.SHIPS).

## Remarks

The map, each hull array and every offset pair are deeply frozen. It covers every
hardpoint of every player-flyable hull. Importing this module adds only the compact
offset map; it does not import the ship or outfitting catalogues.

## Example

```ts
import { SHIP_GUNSIGHTS } from '@elite-dangerous-almanac/core/ships/gunsights';

SHIP_GUNSIGHTS.SideWinder?.length; // -> 2
SHIP_GUNSIGHTS.SideWinder?.[0]; // -> [-2.1956754, -1.166162]
```
