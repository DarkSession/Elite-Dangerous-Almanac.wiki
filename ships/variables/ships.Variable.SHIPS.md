[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SHIPS

# Variable: SHIPS

> `const` **SHIPS**: readonly [`Ship`](../wiki/ships.Interface.Ship)[]

Defined in: [src/ships/ships.ts:161](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/abc72da740b97eabc33e5ef89b14780a642729df/typescript/src/ships/ships.ts#L161)

Every player-flyable ship hull, in Frontier's shipyard order — roughly the order the
hulls were introduced, beginning with the Sidewinder.

## Example

```ts
import { SHIPS } from '@elite-dangerous-almanac/core/ships/ships';

SHIPS.length;                                  // -> 48
SHIPS.find((s) => s.symbol === 'Anaconda')?.name; // -> 'Anaconda'
```
