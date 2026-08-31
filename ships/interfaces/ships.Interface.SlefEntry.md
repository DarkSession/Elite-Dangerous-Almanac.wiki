[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / SlefEntry

# Interface: SlefEntry

Defined in: [src/ships/slef.ts:199](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/slef.ts#L199)

One `{ header, data }` pair in a SLEF export.

## Properties

### data

> `readonly` **data**: [`LoadoutEvent`](../wiki/ships.Interface.LoadoutEvent)

Defined in: [src/ships/slef.ts:203](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/slef.ts#L203)

The fitted-ship loadout.

***

### header

> `readonly` **header**: [`SlefHeader`](../wiki/ships.Interface.SlefHeader)

Defined in: [src/ships/slef.ts:201](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/slef.ts#L201)

Which app produced this entry.
