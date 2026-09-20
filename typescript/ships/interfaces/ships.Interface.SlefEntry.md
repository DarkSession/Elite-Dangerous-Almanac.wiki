[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SlefEntry

# Interface: SlefEntry

Defined in: [src/ships/slef.ts:199](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/typescript/src/ships/slef.ts#L199)

One `{ header, data }` pair in a SLEF export.

## Properties

### data

> `readonly` **data**: [`LoadoutEvent`](../wiki/ships.Interface.LoadoutEvent)

Defined in: [src/ships/slef.ts:203](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/typescript/src/ships/slef.ts#L203)

The fitted-ship loadout.

***

### header

> `readonly` **header**: [`SlefHeader`](../wiki/ships.Interface.SlefHeader)

Defined in: [src/ships/slef.ts:201](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/typescript/src/ships/slef.ts#L201)

Which app produced this entry.
