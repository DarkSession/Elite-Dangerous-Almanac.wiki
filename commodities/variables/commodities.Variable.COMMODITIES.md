[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / COMMODITIES

# Variable: COMMODITIES

> `const` **COMMODITIES**: readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[]

Defined in: [src/commodities/commodities-standard.ts:34](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/commodities/commodities-standard.ts#L34)

All 257 standard commodities, in Frontier's registry order.

## Remarks

Every record has `rare: false`. The array and its records are frozen.

## Example

```ts
import { COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-standard';

COMMODITIES.length; // -> 257
COMMODITIES.find((c) => c.symbol === 'Gold')?.category; // -> 'Metals'
```
