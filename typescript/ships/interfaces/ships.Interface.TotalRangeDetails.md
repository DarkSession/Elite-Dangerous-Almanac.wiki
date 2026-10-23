[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / TotalRangeDetails

# Interface: TotalRangeDetails

Defined in: [src/ships/jump-range.ts:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/jump-range.ts#L58)

A multi-jump tank-range result and the number of jumps that produce it.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### jumps

> `readonly` **jumps**: `number`

Defined in: [src/ships/jump-range.ts:62](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/jump-range.ts#L62)

Jumps made before the available fuel is exhausted.

***

### range

> `readonly` **range**: `number`

Defined in: [src/ships/jump-range.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/ships/jump-range.ts#L60)

Sum of the successive jumps as the tank drains, in light-years.
