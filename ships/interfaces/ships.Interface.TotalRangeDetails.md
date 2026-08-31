[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / TotalRangeDetails

# Interface: TotalRangeDetails

Defined in: [src/ships/jump-range.ts:58](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/jump-range.ts#L58)

A multi-jump tank-range result and the number of jumps that produce it.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### jumps

> `readonly` **jumps**: `number`

Defined in: [src/ships/jump-range.ts:62](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/jump-range.ts#L62)

Jumps made before the available fuel is exhausted.

***

### range

> `readonly` **range**: `number`

Defined in: [src/ships/jump-range.ts:60](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/ships/jump-range.ts#L60)

Sum of the successive jumps as the tank drains, in light-years.
