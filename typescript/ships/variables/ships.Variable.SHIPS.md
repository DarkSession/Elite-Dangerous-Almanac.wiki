[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SHIPS

# Variable: SHIPS

> `const` **SHIPS**: readonly [`Ship`](../wiki/ships.Interface.Ship)[]

Defined in: [src/ships/ships.ts:160](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/typescript/src/ships/ships.ts#L160)

Every player-flyable ship hull, in Frontier's shipyard order — roughly the order the
hulls were introduced, beginning with the Sidewinder.

## Example

```ts
import { SHIPS } from '@elite-dangerous-almanac/core/ships/ships';

SHIPS.find((s) => s.symbol === 'Anaconda')?.name; // -> 'Anaconda'
```
