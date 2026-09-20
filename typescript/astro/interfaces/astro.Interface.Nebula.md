[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / Nebula

# Interface: Nebula

Defined in: [src/astro/nebulae.ts:66](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/nebulae.ts#L66)

One catalogued nebula and where it sits in the galaxy.

## Remarks

A nebula is a volume, but the catalogue records a single reference point — the
position of [Nebula.system](#system), the system it is catalogued at. Distances
computed from it are therefore "distance to the catalogued system", not distance
to the nebula's edge.

## Extended by

- [`NebulaWithDistance`](../wiki/astro.Interface.NebulaWithDistance)

## Properties

### name

> `readonly` **name**: `string`

Defined in: [src/astro/nebulae.ts:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/nebulae.ts#L72)

Display name, e.g. `"Witch Head Nebula"`. For procedurally-named nebulae this
is usually the system name, sometimes with a community name appended in
parentheses (`"Aemonz WZ-Y e6771 (Lazurite Nebula)"`).

***

### regionId

> `readonly` **regionId**: `number`

Defined in: [src/astro/nebulae.ts:91](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/nebulae.ts#L91)

Id of the galactic codex region the nebula sits in, 1–42.

#### Remarks

Resolve it to a name with `getCodexRegion` from `./codex-region` — that
costs ~9 KiB of region metadata rather than the ~208 KiB lookup grid
`findCodexRegionAt` needs.

***

### system

> `readonly` **system**: `string`

Defined in: [src/astro/nebulae.ts:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/nebulae.ts#L74)

The in-game system the nebula is catalogued at, e.g. `"Witch Head Sector IR-W c1-8"`.

***

### type

> `readonly` **type**: [`NebulaType`](../wiki/astro.TypeAlias.NebulaType)

Defined in: [src/astro/nebulae.ts:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/nebulae.ts#L82)

Which class of nebula this is.

***

### x

> `readonly` **x**: `number`

Defined in: [src/astro/nebulae.ts:76](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/nebulae.ts#L76)

Galactic X of the catalogued system, in light-years (Sol at origin).

***

### y

> `readonly` **y**: `number`

Defined in: [src/astro/nebulae.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/nebulae.ts#L78)

Galactic Y of the catalogued system, in light-years (Sol at origin).

***

### z

> `readonly` **z**: `number`

Defined in: [src/astro/nebulae.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/astro/nebulae.ts#L80)

Galactic Z of the catalogued system, in light-years (Sol at origin).
