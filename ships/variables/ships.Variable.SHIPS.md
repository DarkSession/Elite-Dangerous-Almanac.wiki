[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SHIPS

# Variable: SHIPS

> `const` **SHIPS**: readonly [`Ship`](../wiki/ships.Interface.Ship)[]

Defined in: [src/ships/ships.ts:160](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/ships.ts#L160)

Every player-flyable ship hull, in Frontier's shipyard order — roughly the order the
hulls were introduced, beginning with the Sidewinder.

## Example

```ts
import { SHIPS } from '@elite-dangerous-almanac/core/ships/ships';

SHIPS.find((s) => s.symbol === 'Anaconda')?.name; // -> 'Anaconda'
```
