[@elite-dangerous-almanac/core](../wiki/modules) / ships/modules-hardpoint

# ships/modules-hardpoint

The **hardpoint** modules — the `hardpoint` outfitting category: the weapons and
tools mounted on a hardpoint (lasers, multi-cannons, missile and mine launchers,
mining lasers, the various Thargoid/Guardian hardpoints, …).

These are the modules that carry a [OutfittingModule.mount](../wiki/ships.Interface.OutfittingModule#mount)
(Fixed / Gimballed / Turreted) and, for launchers, a
[OutfittingModule.guidance](../wiki/ships.Interface.OutfittingModule#guidance). The other categories live in
`./modules-core`, `./modules-internal` and `./modules-utility`, so importing
this module never bundles them.

Identity from EDCD FDevIDs (`outfitting.csv`), stats from EDCD/coriolis-data,
joined on `symbol`; see [`data/ships/SOURCES.md`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/data/ships/SOURCES.md).

## Variables

- [HARDPOINT\_MODULES](../wiki/ships.modules-hardpoint.Variable.HARDPOINT_MODULES)
