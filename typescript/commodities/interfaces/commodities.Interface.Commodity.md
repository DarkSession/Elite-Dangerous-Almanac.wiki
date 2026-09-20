[@elite-dangerous-almanac/core](../wiki/modules) / [commodities](../wiki/commodities) / Commodity

# Interface: Commodity

Defined in: [src/commodities/commodities.ts:95](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/commodities/commodities.ts#L95)

One tradable commodity in Frontier's market registry.

## Remarks

A pure id/name/category record — this is the commodity registry, not a price
sheet, so it carries no buy/sell price, supply, demand or producing station.
Whether it is a rare good is the [Commodity.rare](#rare) flag; a rare's origin
station is not carried (the library has no station registry to key it against).

## Properties

### category

> `readonly` **category**: [`CommodityCategory`](../wiki/commodities.TypeAlias.CommodityCategory)

Defined in: [src/commodities/commodities.ts:106](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/commodities/commodities.ts#L106)

The market group this commodity is sold under.

***

### name

> `readonly` **name**: `string`

Defined in: [src/commodities/commodities.ts:104](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/commodities/commodities.ts#L104)

Display name, e.g. `"Platinum"`.

***

### rare

> `readonly` **rare**: `boolean`

Defined in: [src/commodities/commodities.ts:115](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/commodities/commodities.ts#L115)

Whether this is a **rare** commodity — a location-specific luxury good produced
at a single station — rather than a standard market good.

#### Remarks

Derived from the catalogue the record lives in: every [RARE\_COMMODITIES](../wiki/commodities.Variable.RARE_COMMODITIES)
record is `true`, every [COMMODITIES](../wiki/commodities.Variable.COMMODITIES) record is `false`.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/commodities/commodities.ts:102](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/commodities/commodities.ts#L102)

Frontier's internal symbol, e.g. `"Platinum"` — the id the market and player
journal report (case-insensitively, so `"platinum"` matches). This is the same
field, with the same meaning, as `symbol` on a ship, module or material, and is
the commodity's key.
