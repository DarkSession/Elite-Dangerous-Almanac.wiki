[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / MobilityCapacitorOptions

# Interface: MobilityCapacitorOptions

Defined in: [src/ships/build-metrics.ts:159](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/build-metrics.ts#L159)

Optional load and ENG allocation for [BuildMetrics.mobilityCapacitorMetricsResult](../wiki/ships.Class.BuildMetrics#mobilitycapacitormetricsresult).

## Extends

- [`JumpOptions`](../wiki/ships.Interface.JumpOptions)

## Properties

### cargo?

> `readonly` `optional` **cargo?**: `number`

Defined in: [src/ships/build-metrics.ts:122](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/build-metrics.ts#L122)

Finite non-negative cargo load, in tonnes. Defaults to `0` (unladen).

#### Inherited from

[`JumpOptions`](../wiki/ships.Interface.JumpOptions).[`cargo`](../wiki/ships.Interface.JumpOptions#cargo)

***

### enginesPips?

> `readonly` `optional` **enginesPips?**: `number`

Defined in: [src/ships/build-metrics.ts:164](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/build-metrics.ts#L164)

Pips assigned to the engines capacitor, `0`–`4`. Defaults to `4`, which reproduces
[BuildMetrics.mobilityMetricsResult](../wiki/ships.Class.BuildMetrics#mobilitymetricsresult) exactly.

***

### fuel?

> `readonly` `optional` **fuel?**: `number`

Defined in: [src/ships/build-metrics.ts:120](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/build-metrics.ts#L120)

Finite non-negative fuel load, in tonnes. Defaults to the full main tank.

#### Inherited from

[`JumpOptions`](../wiki/ships.Interface.JumpOptions).[`fuel`](../wiki/ships.Interface.JumpOptions#fuel)
