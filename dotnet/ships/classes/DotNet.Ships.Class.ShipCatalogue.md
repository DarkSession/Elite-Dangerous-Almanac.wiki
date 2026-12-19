[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ShipCatalogue

# Class: ShipCatalogue

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs#L25)

The Elite Dangerous ship catalogue: every player-flyable hull's identity, stats and slot layout, with the lookups that turn an internal symbol or a display name into a hull.

## Remarks

There is one list of hulls and it is small, so the lookups take no catalogue argument: they always search [`All`](../wiki/DotNet.Ships.Class.ShipCatalogue#all). Stock module identities live in the default loadouts, which keeps this hull catalogue independent of them.

Symbols and entitlements come from EDCD FDevIDs, with exact English display names and stat corrections verified in-game. The remaining stats and the slot layout come primarily from EDCD coriolis-data. See `data/ships/SOURCES.md` for provenance and `ATTRIBUTIONS.md` for credit.

## Properties

### All

> `static` **All**: `IReadOnlyList<`[`Ship`](../wiki/DotNet.Ships.Record.Ship)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs:39](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs#L39)

Every player-flyable hull, in Frontier's shipyard order — roughly the order the hulls were introduced, beginning with the Sidewinder.

## Methods

### FindByName()

> `static` **FindByName**(`name`): [`Ship`](../wiki/DotNet.Ships.Record.Ship)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs:55](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs#L55)

Finds a hull by its display name.

#### Parameters

##### name

`string?`

The display name as the shipyard spells it, such as `Imperial Clipper`. Leading and trailing whitespace and case are ignored; matching is otherwise exact.

#### Returns

[`Ship`](../wiki/DotNet.Ships.Record.Ship)`?`

The hull, or `null` when no hull has that name.

### FindBySymbol()

> `static` **FindBySymbol**(`symbol`): [`Ship`](../wiki/DotNet.Ships.Record.Ship)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs#L47)

Finds a hull by its internal symbol.

#### Parameters

##### symbol

`string?`

The internal identifier, such as `Empire_Trader`. Leading and trailing whitespace and case are ignored, so the journal's lower-cased form resolves too.

#### Returns

[`Ship`](../wiki/DotNet.Ships.Record.Ship)`?`

The hull, or `null` when no hull has that symbol.

### FindSlots()

> `static` **FindSlots**(`symbol`): [`ShipSlots`](../wiki/DotNet.Ships.Record.ShipSlots)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ShipCatalogue.cs#L63)

A hull's slot layout, ready to enumerate.

#### Parameters

##### symbol

`string?`

The internal identifier. Whitespace and case are ignored.

#### Returns

[`ShipSlots`](../wiki/DotNet.Ships.Record.ShipSlots)`?`

The layout, or `null` when no hull has that symbol. Every carried hull has a layout, so a symbol that resolves always answers one.
