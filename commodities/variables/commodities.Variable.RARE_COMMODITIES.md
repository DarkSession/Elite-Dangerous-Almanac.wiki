[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / RARE\_COMMODITIES

# Variable: RARE\_COMMODITIES

> `const` **RARE\_COMMODITIES**: readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[]

Defined in: [src/commodities/commodities-rare.ts:34](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/commodities/commodities-rare.ts#L34)

All 142 rare commodities, in Frontier's registry order.

## Remarks

Every record has `rare: true`. The array and its records are frozen. A rare's
origin station is not carried — the CSV's `market_id` is dropped, since the library
has no station registry to resolve it against.

## Example

```ts
import { RARE_COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-rare';

RARE_COMMODITIES.length; // -> 142
RARE_COMMODITIES.find((c) => c.symbol === 'LavianBrandy')?.name; // -> 'Lavian Brandy'
```
