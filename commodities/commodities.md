[@elite-dangerous-almanac/core](../wiki/modules) / commodities

# commodities

Elite Dangerous market commodities — the goods traded at station commodity
markets, standard and rare.

Every lookup searches both registries by default — import the function and call
it:

```ts
import { getCommodityByName, commoditiesInCategory } from '@elite-dangerous-almanac/core/commodities';

getCommodityByName('gold')?.category;   // -> 'Metals'
commoditiesInCategory('Metals').length; // -> every metal, standard and rare
```

The by-key lookups also take an optional trailing argument to **narrow** the search
to one registry, or to an array you have filtered yourself. It must be one of the
exported catalogues *by reference*; `ALL_COMMODITIES` (or omitting it) is the one
that answers from an index rather than a scan:

```ts
import { getCommodityByName } from '@elite-dangerous-almanac/core/commodities';
import { COMMODITIES } from '@elite-dangerous-almanac/core/commodities/commodities-standard';

getCommodityByName('lavian brandy', COMMODITIES); // -> null; it is a rare
```

A lookup that returns an array takes no catalogue — narrow its result with
`.filter()`:

```ts
import { commoditiesInCategory } from '@elite-dangerous-almanac/core/commodities';

commoditiesInCategory('Metals').filter((c) => !c.rare).length; // -> the standard ones only
```

## Interfaces

- [Commodity](../wiki/commodities.Interface.Commodity)

## Type Aliases

- [CommodityCategory](../wiki/commodities.TypeAlias.CommodityCategory)

## Variables

- [ALL\_COMMODITIES](../wiki/commodities.Variable.ALL_COMMODITIES)
- [COMMODITIES](../wiki/commodities.Variable.COMMODITIES)
- [RARE\_COMMODITIES](../wiki/commodities.Variable.RARE_COMMODITIES)

## Functions

- [commoditiesInCategory](../wiki/commodities.Function.commoditiesInCategory)
- [getCommodityByName](../wiki/commodities.Function.getCommodityByName)
- [getCommodityBySymbol](../wiki/commodities.Function.getCommodityBySymbol)
