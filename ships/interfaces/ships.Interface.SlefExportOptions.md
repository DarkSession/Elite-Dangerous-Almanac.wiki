[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SlefExportOptions

# Interface: SlefExportOptions

Defined in: [src/ships/ship-loadout.ts:457](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/ship-loadout.ts#L457)

As [LoadoutExportOptions](../wiki/ships.Interface.LoadoutExportOptions), plus the SLEF envelope — see [ShipLoadout.toSlef](../wiki/ships.Class.ShipLoadout#toslef).

## Extends

- [`LoadoutExportOptions`](../wiki/ships.Interface.LoadoutExportOptions)

## Properties

### credits?

> `readonly` `optional` **credits?**: `"retail"` \| `"source"`

Defined in: [src/ships/ship-loadout.ts:453](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/ship-loadout.ts#L453)

Which credits to quote. `'retail'` — the default — prices the build from the
catalogue: the bare hull's `hullCost`, every fitted module's list price, and a
`Rebuy` of 5% of the two.

`'source'` quotes the [source purchase record](../wiki/ships.Class.ShipLoadout#sourcepurchase)
instead — `HullValue`, `ModulesValue`, `Rebuy` and the per-module `Value` figures
exactly as the capture stated them, and nothing at all for a build that has no such
record. Each figure stays pinned to what it was paid for, so a fit that stops
matching the capture **narrows** the export rather than staling it: a swapped slot
exports unpriced, and `ModulesValue` and `Rebuy` go once any priced module has been
swapped or removed, or a core internal stocked at import. `HullValue` names no slot
and always stands. The guide *Working with SLEF* covers the boundary cases,
including the one narrowing this cannot detect — a module the capture listed but
never priced.

#### Inherited from

[`LoadoutExportOptions`](../wiki/ships.Interface.LoadoutExportOptions).[`credits`](../wiki/ships.Interface.LoadoutExportOptions#credits)

***

### explicitPower?

> `readonly` `optional` **explicitPower?**: `boolean`

Defined in: [src/ships/ship-loadout.ts:436](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/ship-loadout.ts#L436)

Write `On: true` / `Priority: 0` on modules that carry neither — as a journal
always does and a build assembled here never does. Off by default, following
SLEF's "require what is necessary, do not force the rest".

#### Inherited from

[`LoadoutExportOptions`](../wiki/ships.Interface.LoadoutExportOptions).[`explicitPower`](../wiki/ships.Interface.LoadoutExportOptions#explicitpower)

***

### header

> `readonly` **header**: [`SlefHeader`](../wiki/ships.Interface.SlefHeader)

Defined in: [src/ships/ship-loadout.ts:464](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/ship-loadout.ts#L464)

The envelope header identifying the exporting application.

SLEF attribution belongs to the application producing the export, not to this
calculation library, so callers must provide it.

***

### indent?

> `readonly` `optional` **indent?**: `number`

Defined in: [src/ships/ship-loadout.ts:466](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/ship-loadout.ts#L466)

Spaces per indent for [ShipLoadout.toSlefString](../wiki/ships.Class.ShipLoadout#toslefstring). `0` (the default) is compact.

***

### moduleOrder?

> `readonly` `optional` **moduleOrder?**: `"fitted"` \| `"slots"`

Defined in: [src/ships/ship-loadout.ts:430](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/ship-loadout.ts#L430)

Module order. `'fitted'` — the default — keeps the order the build carries: an
import's own `Modules[]` order, or the order modules were fitted. `'slots'`
re-orders into outfitting-panel order; a module in a slot the hull's layout does
not describe keeps its relative position at the end rather than being dropped.

#### Inherited from

[`LoadoutExportOptions`](../wiki/ships.Interface.LoadoutExportOptions).[`moduleOrder`](../wiki/ships.Interface.LoadoutExportOptions#moduleorder)
