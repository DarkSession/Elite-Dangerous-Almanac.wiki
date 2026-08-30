[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SHIPS

# Variable: SHIPS

> `const` **SHIPS**: readonly [`Ship`](../wiki/ships.Interface.Ship)[]

Defined in: [src/ships/ships.ts:161](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/ships.ts#L161)

Every player-flyable ship hull, in Frontier's shipyard order — roughly the order the
hulls were introduced, beginning with the Sidewinder.

## Example

```ts
import { SHIPS } from '@elite-dangerous-almanac/core/ships/ships';

SHIPS.length;                                  // -> 48
SHIPS.find((s) => s.symbol === 'Anaconda')?.name; // -> 'Anaconda'
```
