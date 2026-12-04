[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / MobilityCapacitorOptions

# Interface: MobilityCapacitorOptions

Defined in: [src/ships/build-metrics.ts:160](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/build-metrics.ts#L160)

Optional load and ENG allocation for [BuildMetrics.mobilityCapacitorMetricsResult](../wiki/ships.Class.BuildMetrics#mobilitycapacitormetricsresult).

## Extends

- [`JumpOptions`](../wiki/ships.Interface.JumpOptions)

## Properties

### cargo?

> `readonly` `optional` **cargo?**: `number`

Defined in: [src/ships/build-metrics.ts:123](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/build-metrics.ts#L123)

Finite non-negative cargo load, in tonnes. Defaults to `0` (unladen).

#### Inherited from

[`JumpOptions`](../wiki/ships.Interface.JumpOptions).[`cargo`](../wiki/ships.Interface.JumpOptions#cargo)

***

### enginesPips?

> `readonly` `optional` **enginesPips?**: `number`

Defined in: [src/ships/build-metrics.ts:165](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/build-metrics.ts#L165)

Pips assigned to the engines capacitor, `0`–`4`. Defaults to `4`, which reproduces
[BuildMetrics.mobilityMetricsResult](../wiki/ships.Class.BuildMetrics#mobilitymetricsresult) exactly.

***

### fuel?

> `readonly` `optional` **fuel?**: `number`

Defined in: [src/ships/build-metrics.ts:121](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/build-metrics.ts#L121)

Finite non-negative fuel load, in tonnes. Defaults to the full main tank.

#### Inherited from

[`JumpOptions`](../wiki/ships.Interface.JumpOptions).[`fuel`](../wiki/ships.Interface.JumpOptions#fuel)
