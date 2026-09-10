[@elite-dangerous-almanac/core](../wiki/modules) / [ships/default-loadouts](../wiki/ships.default-loadouts) / DefaultLoadout

# Interface: DefaultLoadout

Defined in: [src/ships/default-loadouts.ts:29](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/ships/default-loadouts.ts#L29)

A hull's ready-to-fly module fit as supplied by the shipyard.

## Properties

### modules

> `readonly` **modules**: readonly [`DefaultLoadoutModule`](../wiki/ships.default-loadouts.Interface.DefaultLoadoutModule)[]

Defined in: [src/ships/default-loadouts.ts:37](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/ships/default-loadouts.ts#L37)

Fitted modules in outfitting-panel order. Empty optional, hardpoint and utility
mounts are omitted; armour, the seven core internals, planetary approach suite
and built-in cargo hatch are always present.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/default-loadouts.ts:31](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6c0cf030c1a2d20b6473b99ebdfb44b383e8613d/typescript/src/ships/default-loadouts.ts#L31)

Frontier hull symbol, e.g. `"SideWinder"`.
