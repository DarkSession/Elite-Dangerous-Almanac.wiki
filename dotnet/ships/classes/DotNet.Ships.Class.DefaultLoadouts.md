[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / DefaultLoadouts

# Class: DefaultLoadouts

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/DefaultLoadouts.cs:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/DefaultLoadouts.cs#L35)

The stock module loadout for every player-flyable ship.

## Remarks

Each record is deliberately small: a hull symbol, and the journal-compatible slot and module symbols fitted when the ship is supplied. Read it where an application needs the identities without the outfitting catalogue behind them.

The stock builds come from EDSY, with coriolis-data and captured Frontier journal loadouts supplying or corroborating the advanced planetary approach suite and the cargo hatches. See `data/ships/SOURCES.md`.

## Properties

### All

> `static` **All**: `IReadOnlyList<`[`DefaultLoadout`](../wiki/DotNet.Ships.Record.DefaultLoadout)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/DefaultLoadouts.cs:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/DefaultLoadouts.cs#L41)

Every hull's default loadout, in the ship catalogue's own order.

#### Remarks

The list and its nested module lists refuse mutation.

## Methods

### Find()

> `static` **Find**(`shipSymbol`): [`DefaultLoadout`](../wiki/DotNet.Ships.Record.DefaultLoadout)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/DefaultLoadouts.cs:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/DefaultLoadouts.cs#L48)

Looks up a hull's default module loadout by symbol, ignoring case.

#### Parameters

##### shipSymbol

`string?`

The hull symbol. Leading and trailing whitespace and letter case are ignored.

#### Returns

[`DefaultLoadout`](../wiki/DotNet.Ships.Record.DefaultLoadout)`?`

The default loadout, or `null` where the hull is unknown.
