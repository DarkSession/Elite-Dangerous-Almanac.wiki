[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / RARE\_COMMODITIES

# Variable: RARE\_COMMODITIES

> `const` **RARE\_COMMODITIES**: readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[]

Defined in: [src/commodities/commodities-rare.ts:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/commodities/commodities-rare.ts#L33)

Every rare commodity, in Frontier's registry order.

## Remarks

Every record has `rare: true`. The array and its records are frozen. A rare's
origin station is not carried — the CSV's `market_id` is dropped, since the library
has no station registry to resolve it against.

## Example

```ts
import { RARE_COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-rare';

RARE_COMMODITIES.find((c) => c.symbol === 'LavianBrandy')?.name; // -> 'Lavian Brandy'
```
