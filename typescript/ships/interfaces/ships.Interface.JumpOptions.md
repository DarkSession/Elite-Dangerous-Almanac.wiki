[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / JumpOptions

# Interface: JumpOptions

Defined in: [src/ships/build-metrics.ts:119](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/build-metrics.ts#L119)

Optional mass overrides for a single calculation.

## Extended by

- [`MobilityCapacitorOptions`](../wiki/ships.Interface.MobilityCapacitorOptions)

## Properties

### cargo?

> `readonly` `optional` **cargo?**: `number`

Defined in: [src/ships/build-metrics.ts:123](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/build-metrics.ts#L123)

Finite non-negative cargo load, in tonnes. Defaults to `0` (unladen).

***

### fuel?

> `readonly` `optional` **fuel?**: `number`

Defined in: [src/ships/build-metrics.ts:121](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/ships/build-metrics.ts#L121)

Finite non-negative fuel load, in tonnes. Defaults to the full main tank.
