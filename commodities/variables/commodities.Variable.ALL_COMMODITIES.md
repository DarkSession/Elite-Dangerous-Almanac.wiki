[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / ALL\_COMMODITIES

# Variable: ALL\_COMMODITIES

> `const` **ALL\_COMMODITIES**: readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[]

Defined in: [src/commodities/commodities-all.ts:25](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/commodities/commodities-all.ts#L25)

Every commodity, standard first then rare.

## Example

```ts
import { ALL_COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-all';

ALL_COMMODITIES.find((commodity) => commodity.symbol === 'LavianBrandy')?.rare; // -> true
```
