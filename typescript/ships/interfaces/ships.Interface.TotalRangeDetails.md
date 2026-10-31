[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / TotalRangeDetails

# Interface: TotalRangeDetails

Defined in: [src/ships/jump-range.ts:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/jump-range.ts#L58)

A multi-jump tank-range result and the number of jumps that produce it.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### jumps

> `readonly` **jumps**: `number`

Defined in: [src/ships/jump-range.ts:62](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/jump-range.ts#L62)

Jumps made before the available fuel is exhausted.

***

### range

> `readonly` **range**: `number`

Defined in: [src/ships/jump-range.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/jump-range.ts#L60)

Sum of the successive jumps as the tank drains, in light-years.
