[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageSplit

# Interface: DamageSplit

Defined in: [src/ships/weapons.ts:132](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/weapons.ts#L132)

Damage split across the established, unclassified and anti-xeno types, in the same
unit as the figure it splits (for example, damage per second when splitting DPS).

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### absolute

> `readonly` **absolute**: `number`

Defined in: [src/ships/weapons.ts:140](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/weapons.ts#L140)

Absolute share — the part no resistance reduces.

***

### antiXeno

> `readonly` **antiXeno**: `number`

Defined in: [src/ships/weapons.ts:147](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/weapons.ts#L147)

The part effective against Thargoids. Overlays conventional damage rather than
partitioning it, so it is not part of the conventional total.

***

### explosive

> `readonly` **explosive**: `number`

Defined in: [src/ships/weapons.ts:138](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/weapons.ts#L138)

Explosive share.

***

### kinetic

> `readonly` **kinetic**: `number`

Defined in: [src/ships/weapons.ts:134](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/weapons.ts#L134)

Kinetic share.

***

### thermal

> `readonly` **thermal**: `number`

Defined in: [src/ships/weapons.ts:136](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/weapons.ts#L136)

Thermal share.

***

### unclassified?

> `readonly` `optional` **unclassified?**: `number`

Defined in: [src/ships/weapons.ts:142](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/weapons.ts#L142)

Damage unclassified by in-game verification. Absent when zero.
