[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / CommodityCategory

# Type Alias: CommodityCategory

> **CommodityCategory** = `"Chemicals"` \| `"Consumer Items"` \| `"Foods"` \| `"Industrial Materials"` \| `"Legal Drugs"` \| `"Machinery"` \| `"Medicines"` \| `"Metals"` \| `"Minerals"` \| `"NonMarketable"` \| `"Salvage"` \| `"Slavery"` \| `"Technology"` \| `"Textiles"` \| `"Waste"` \| `"Weapons"`

Defined in: [src/commodities/commodities.ts:68](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6bfb9f530ceaf5a8e4c518c34e5a2057e781260f/typescript/src/commodities/commodities.ts#L68)

A market group — the shelf a commodity sits on at the commodity market.

## Remarks

These are Frontier's own category strings (spelled with spaces where the game
spells them so, e.g. `"Consumer Items"`). Both standard and rare commodities draw
from the same set; the rare registry uses only a subset of these groups.
`"NonMarketable"` is Frontier's group for goods that are not freely traded (its one
member is Limpets).
