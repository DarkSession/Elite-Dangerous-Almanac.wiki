[@elite-dangerous-almanac/core](../wiki/modules) / astro/codex-region-lookup

# astro/codex-region-lookup

Resolve a coordinate or system address to its Elite Dangerous **galactic codex
region**.

The region a system belongs to is fixed by its position on a flat ≈49.35 ly
(`4096 / 83` ly) grid over the galactic plane. Each region's cells are stored as
run-length geometry in [`data/astro/galactic-region-cells.jsonc`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/data/astro/galactic-region-cells.jsonc) (kept separate
from the lightweight metadata so metadata-only consumers never bundle it); this
module rebuilds a per-row lookup index from them. The per-region metadata objects
live in `./codex-region`.

Two lookups are provided, matching the two things the game calls "the region":
- [findCodexRegionAt](../wiki/astro.codex-region-lookup.Function.findCodexRegionAt) — the region at a set of coordinates (what the codex
  records a discovery against, and what is shown when jumping *into* a system).
- [findCodexRegionForBoxel](../wiki/astro.codex-region-lookup.Function.findCodexRegionForBoxel) — the region of a system's boxel `0/0/0` corner
  (what the journal and the codex main page display for the system).

These can differ near a region border; see the upstream discussion linked in the
data file's attribution.

Algorithm ported from klightspeed's EliteDangerousRegionMap (`RegionMap.js`).
See [ATTRIBUTIONS.md](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/ATTRIBUTIONS.md) for credit and licence terms.

## Interfaces

- [BoxelCodexRegionLookup](../wiki/astro.codex-region-lookup.Interface.BoxelCodexRegionLookup)
- [CodexRegionPoint](../wiki/astro.codex-region-lookup.Interface.CodexRegionPoint)

## Variables

- [CODEX\_REGION\_MAP\_LY\_PER\_CELL](../wiki/astro.codex-region-lookup.Variable.CODEX_REGION_MAP_LY_PER_CELL)
- [CODEX\_REGION\_MAP\_X0](../wiki/astro.codex-region-lookup.Variable.CODEX_REGION_MAP_X0)
- [CODEX\_REGION\_MAP\_Y0](../wiki/astro.codex-region-lookup.Variable.CODEX_REGION_MAP_Y0)
- [CODEX\_REGION\_MAP\_Z0](../wiki/astro.codex-region-lookup.Variable.CODEX_REGION_MAP_Z0)

## Functions

- [findCodexRegionAt](../wiki/astro.codex-region-lookup.Function.findCodexRegionAt)
- [findCodexRegionForBoxel](../wiki/astro.codex-region-lookup.Function.findCodexRegionForBoxel)

## References

### SystemAddressInput

Re-exports [SystemAddressInput](../wiki/astro.TypeAlias.SystemAddressInput)
