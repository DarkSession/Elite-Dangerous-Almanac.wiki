[@elite-dangerous-almanac/core](../wiki/modules) / ships/default-loadouts

# ships/default-loadouts

The stock module loadout for every player-flyable ship.

Each record is deliberately small: a hull symbol plus the journal-compatible slot
and module symbols fitted when the ship is supplied. Use [getDefaultLoadout](../wiki/ships.default-loadouts.Function.getDefaultLoadout)
when an application needs the identities without pulling in the outfitting catalogue;
use `ShipLoadout.default` (in `./ship-loadout`) when it needs a live, calculated build.

Stock builds come from EDSY, with coriolis-data and captured Frontier journal
loadouts supplying or corroborating the advanced planetary approach suite and cargo
hatches; see [`data/ships/SOURCES.md`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/data/ships/SOURCES.md).

## Interfaces

- [DefaultLoadout](../wiki/ships.default-loadouts.Interface.DefaultLoadout)
- [DefaultLoadoutModule](../wiki/ships.default-loadouts.Interface.DefaultLoadoutModule)

## Variables

- [DEFAULT\_LOADOUTS](../wiki/ships.default-loadouts.Variable.DEFAULT_LOADOUTS)

## Functions

- [getDefaultLoadout](../wiki/ships.default-loadouts.Function.getDefaultLoadout)
