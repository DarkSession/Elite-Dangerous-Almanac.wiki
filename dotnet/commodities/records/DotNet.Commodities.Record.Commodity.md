[EliteDangerousAlmanac](../wiki/DotNet.API) / [Commodities](../wiki/DotNet.Commodities) / Commodity

# Record: Commodity

Defined in: [dotnet/src/EliteDangerousAlmanac/Commodities/Commodity.cs:21](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Commodities/Commodity.cs#L21)

One tradable commodity in Frontier's market registry.

## Remarks

A pure id, name and group record. This is the commodity registry, not a price sheet, so it carries no buy or sell price, no supply, no demand and no producing station. A rare good's origin station is not carried either, because the library has no station registry to key it against.

## Constructors

### new Commodity()

> **new Commodity**(`Symbol`, `Name`, `Category`, `Rare`)

#### Parameters

##### Symbol

`string`

Frontier's internal symbol, such as `Platinum` — the id the market and the player journal report, matched without regard to case. This is the commodity's key.

##### Name

`string`

Display name, such as `Platinum`.

##### Category

[`CommodityCategory`](../wiki/DotNet.Commodities.Enumeration.CommodityCategory)

The market group this commodity is sold under.

##### Rare

`bool`

Whether this is a rare commodity — a location-specific luxury good produced at a single station — rather than a standard market good. It comes from the catalogue the record lives in.

## Properties

### Category

> **Category**: [`CommodityCategory`](../wiki/DotNet.Commodities.Enumeration.CommodityCategory)

The market group this commodity is sold under.

### Name

> **Name**: `string`

Display name, such as `Platinum`.

### Rare

> **Rare**: `bool`

Whether this is a rare commodity — a location-specific luxury good produced at a single station — rather than a standard market good. It comes from the catalogue the record lives in.

### Symbol

> **Symbol**: `string`

Frontier's internal symbol, such as `Platinum` — the id the market and the player journal report, matched without regard to case. This is the commodity's key.
