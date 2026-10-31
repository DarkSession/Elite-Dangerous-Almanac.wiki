[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / ALL\_COMMODITIES

# Variable: ALL\_COMMODITIES

> `const` **ALL\_COMMODITIES**: readonly [`Commodity`](../wiki/commodities.Interface.Commodity)[]

Defined in: [src/commodities/commodities-all.ts:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/commodities/commodities-all.ts#L25)

Every commodity, standard first then rare.

## Example

```ts
import { ALL_COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-all';

ALL_COMMODITIES.find((commodity) => commodity.symbol === 'LavianBrandy')?.rare; // -> true
```
