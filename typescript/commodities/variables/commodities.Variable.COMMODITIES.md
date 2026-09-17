[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / COMMODITIES

# Variable: COMMODITIES

> `const` **COMMODITIES**: readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[]

Defined in: [src/commodities/commodities-standard.ts:34](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/typescript/src/commodities/commodities-standard.ts#L34)

Every standard commodity, in Frontier's registry order.

## Remarks

Every record has `rare: false`. The array and its records are frozen.

## Example

```ts
import { COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-standard';

COMMODITIES.find((c) => c.symbol === 'Gold')?.category; // -> 'Metals'
```
