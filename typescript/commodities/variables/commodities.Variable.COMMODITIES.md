[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / COMMODITIES

# Variable: COMMODITIES

> `const` **COMMODITIES**: readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[]

Defined in: [src/commodities/commodities-standard.ts:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/commodities/commodities-standard.ts#L34)

Every standard commodity, in Frontier's registry order.

## Remarks

Every record has `rare: false`. The array and its records are frozen.

## Example

```ts
import { COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-standard';

COMMODITIES.find((c) => c.symbol === 'Gold')?.category; // -> 'Metals'
```
