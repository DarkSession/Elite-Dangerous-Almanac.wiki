[@elite-dangerous-almanac/core](../wiki/modules) / ships/modules-internal

# ships/modules-internal

The **optional internal** modules — the `internal` outfitting category:
everything that fills an optional internal slot (cargo racks, shield generators,
fuel scoops, refineries, passenger cabins, limpet and planetary controllers,
hull/module reinforcement, …), plus the articles the registry files here that an
optional slot does not take: the hull's own Cargo Hatch and the Guardian hybrid
power plants and distributors, which go in a core mount.

The other categories live in `./modules-core`, `./modules-hardpoint` and
`./modules-utility`, so importing this module never bundles them.

Identity primarily from EDCD FDevIDs (`outfitting.csv`), with the bundle-granted
Vessel Hangar variants from a public CAPI capture; stats from EDCD/coriolis-data and
EDSY, joined on `symbol`. See [`data/ships/SOURCES.md`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/data/ships/SOURCES.md).

## Variables

- [INTERNAL\_MODULES](../wiki/ships.modules-internal.Variable.INTERNAL_MODULES)
