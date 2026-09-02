[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / COMMODITIES

# Variable: COMMODITIES

> `const` **COMMODITIES**: readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[]

Defined in: [src/commodities/commodities-standard.ts:33](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9296cd9ce5d02f16c295088943193a71c0d02695/typescript/src/commodities/commodities-standard.ts#L33)

Every standard commodity, in Frontier's registry order.

## Remarks

Every record has `rare: false`. The array and its records are frozen.

## Example

```ts
import { COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-standard';

COMMODITIES.find((c) => c.symbol === 'Gold')?.category; // -> 'Metals'
```
