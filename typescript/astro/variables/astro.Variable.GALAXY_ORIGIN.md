[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / GALAXY\_ORIGIN

# Variable: GALAXY\_ORIGIN

> `const` **GALAXY\_ORIGIN**: `Readonly`\<[`GalacticPosition`](../wiki/astro.Interface.GalacticPosition)\>

Defined in: [src/astro/galaxy-grid.ts:38](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/astro/galaxy-grid.ts#L38)

The galaxy's origin corner in galactic light-years — the point sector index
`0/0/0` starts at.

## Remarks

Sector and boxel positions are measured from this corner, which is why an
`id64`'s grid position has to be offset by it to become a position relative to
Sol. The same triple is published as `CODEX_REGION_MAP_X0` / `_Y0` / `_Z0` by
`./codex-region-lookup` (where it arrives with the region-cell data); it is
repeated here as a plain constant so converting a coordinate never pulls in the
region grid. A test asserts the two agree.
