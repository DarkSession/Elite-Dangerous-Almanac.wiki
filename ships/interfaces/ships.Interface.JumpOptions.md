[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / JumpOptions

# Interface: JumpOptions

Defined in: [src/ships/build-metrics.ts:118](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/build-metrics.ts#L118)

Optional mass overrides for a single calculation.

## Extended by

- [`MobilityCapacitorOptions`](../wiki/ships.Interface.MobilityCapacitorOptions)

## Properties

### cargo?

> `readonly` `optional` **cargo?**: `number`

Defined in: [src/ships/build-metrics.ts:122](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/build-metrics.ts#L122)

Finite non-negative cargo load, in tonnes. Defaults to `0` (unladen).

***

### fuel?

> `readonly` `optional` **fuel?**: `number`

Defined in: [src/ships/build-metrics.ts:120](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/build-metrics.ts#L120)

Finite non-negative fuel load, in tonnes. Defaults to the full main tank.
