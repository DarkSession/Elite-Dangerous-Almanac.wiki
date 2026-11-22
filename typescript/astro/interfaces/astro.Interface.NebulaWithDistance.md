[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / NebulaWithDistance

# Interface: NebulaWithDistance

Defined in: [src/astro/nebulae.ts:95](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae.ts#L95)

A [Nebula](../wiki/astro.Interface.Nebula) annotated with its distance from a queried point.

## Extends

- [`Nebula`](../wiki/astro.Interface.Nebula)

## Properties

### distanceLy

> `readonly` **distanceLy**: `number`

Defined in: [src/astro/nebulae.ts:97](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae.ts#L97)

Straight-line distance from the queried coordinates, in light-years.

***

### name

> `readonly` **name**: `string`

Defined in: [src/astro/nebulae.ts:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae.ts#L72)

Display name, e.g. `"Witch Head Nebula"`. For procedurally-named nebulae this
is usually the system name, sometimes with a community name appended in
parentheses (`"Aemonz WZ-Y e6771 (Lazurite Nebula)"`).

#### Inherited from

[`Nebula`](../wiki/astro.Interface.Nebula).[`name`](../wiki/astro.Interface.Nebula#name)

***

### regionId

> `readonly` **regionId**: `number`

Defined in: [src/astro/nebulae.ts:91](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae.ts#L91)

Id of the galactic codex region the nebula sits in, 1–42.

#### Remarks

Resolve it to a name with `getCodexRegion` from `./codex-region` — that
costs ~9 KiB of region metadata rather than the ~208 KiB lookup grid
`findCodexRegionAt` needs.

#### Inherited from

[`Nebula`](../wiki/astro.Interface.Nebula).[`regionId`](../wiki/astro.Interface.Nebula#regionid)

***

### system

> `readonly` **system**: `string`

Defined in: [src/astro/nebulae.ts:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae.ts#L74)

The in-game system the nebula is catalogued at, e.g. `"Witch Head Sector IR-W c1-8"`.

#### Inherited from

[`Nebula`](../wiki/astro.Interface.Nebula).[`system`](../wiki/astro.Interface.Nebula#system)

***

### type

> `readonly` **type**: [`NebulaType`](../wiki/astro.TypeAlias.NebulaType)

Defined in: [src/astro/nebulae.ts:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae.ts#L82)

Which class of nebula this is.

#### Inherited from

[`Nebula`](../wiki/astro.Interface.Nebula).[`type`](../wiki/astro.Interface.Nebula#type)

***

### x

> `readonly` **x**: `number`

Defined in: [src/astro/nebulae.ts:76](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae.ts#L76)

Galactic X of the catalogued system, in light-years (Sol at origin).

#### Inherited from

[`Nebula`](../wiki/astro.Interface.Nebula).[`x`](../wiki/astro.Interface.Nebula#x)

***

### y

> `readonly` **y**: `number`

Defined in: [src/astro/nebulae.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae.ts#L78)

Galactic Y of the catalogued system, in light-years (Sol at origin).

#### Inherited from

[`Nebula`](../wiki/astro.Interface.Nebula).[`y`](../wiki/astro.Interface.Nebula#y)

***

### z

> `readonly` **z**: `number`

Defined in: [src/astro/nebulae.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae.ts#L80)

Galactic Z of the catalogued system, in light-years (Sol at origin).

#### Inherited from

[`Nebula`](../wiki/astro.Interface.Nebula).[`z`](../wiki/astro.Interface.Nebula#z)
