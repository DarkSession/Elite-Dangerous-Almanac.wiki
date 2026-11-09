[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SHIPS

# Variable: SHIPS

> `const` **SHIPS**: readonly [`Ship`](../wiki/ships.Interface.Ship)[]

Defined in: [src/ships/ships.ts:166](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/ships.ts#L166)

Every player-flyable ship hull, in Frontier's shipyard order — roughly the order the
hulls were introduced, beginning with the Sidewinder.

## Example

```ts
import { SHIPS } from '@elite-dangerous-almanac/core/ships/ships';

SHIPS.find((s) => s.symbol === 'Anaconda')?.name; // -> 'Anaconda'
```
