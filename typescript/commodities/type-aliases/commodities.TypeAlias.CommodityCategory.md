[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / CommodityCategory

# Type Alias: CommodityCategory

> **CommodityCategory** = `"Chemicals"` \| `"Consumer Items"` \| `"Foods"` \| `"Industrial Materials"` \| `"Legal Drugs"` \| `"Machinery"` \| `"Medicines"` \| `"Metals"` \| `"Minerals"` \| `"NonMarketable"` \| `"Salvage"` \| `"Slavery"` \| `"Technology"` \| `"Textiles"` \| `"Waste"` \| `"Weapons"`

Defined in: [src/commodities/commodities.ts:68](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/commodities/commodities.ts#L68)

A market group — the shelf a commodity sits on at the commodity market.

## Remarks

These are Frontier's own category strings (spelled with spaces where the game
spells them so, e.g. `"Consumer Items"`). Both standard and rare commodities draw
from the same set; the rare registry uses only a subset of these groups.
`"NonMarketable"` is Frontier's group for goods that are not freely traded, such as
Limpets.
