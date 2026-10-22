[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / ALL\_COMMODITIES

# Variable: ALL\_COMMODITIES

> `const` **ALL\_COMMODITIES**: readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[]

Defined in: [src/commodities/commodities-all.ts:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/commodities/commodities-all.ts#L25)

Every commodity, standard first then rare.

## Example

```ts
import { ALL_COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-all';

ALL_COMMODITIES.find((commodity) => commodity.symbol === 'LavianBrandy')?.rare; // -> true
```
