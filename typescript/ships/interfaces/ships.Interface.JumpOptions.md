[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / JumpOptions

# Interface: JumpOptions

Defined in: [src/ships/build-metrics.ts:119](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/build-metrics.ts#L119)

Optional mass overrides for a single calculation.

## Extended by

- [`MobilityCapacitorOptions`](../wiki/ships.Interface.MobilityCapacitorOptions)

## Properties

### cargo?

> `readonly` `optional` **cargo?**: `number`

Defined in: [src/ships/build-metrics.ts:123](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/build-metrics.ts#L123)

Finite non-negative cargo load, in tonnes. Defaults to `0` (unladen).

***

### fuel?

> `readonly` `optional` **fuel?**: `number`

Defined in: [src/ships/build-metrics.ts:121](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/build-metrics.ts#L121)

Finite non-negative fuel load, in tonnes. Defaults to the full main tank.
