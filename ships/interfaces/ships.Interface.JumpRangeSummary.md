[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / JumpRangeSummary

# Interface: JumpRangeSummary

Defined in: [src/ships/build-metrics.ts:359](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L359)

A build's jump ranges at the loads that matter. The three single-jump values and
each total result's `range` are in light-years.

## Properties

### laden

> `readonly` **laden**: `number`

Defined in: [src/ships/build-metrics.ts:368](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L368)

Single jump on a full tank with a full hold.

***

### max

> `readonly` **max**: `number`

Defined in: [src/ships/build-metrics.ts:364](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L364)

Best single jump: no cargo, and only one jump's fuel aboard — the figure the game
and EDSY label "maximum jump range".

***

### totalLaden

> `readonly` **totalLaden**: [`TotalRangeDetails`](../wiki/ships.Interface.TotalRangeDetails)

Defined in: [src/ships/build-metrics.ts:374](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L374)

Summed range and jump count on one full tank, full hold.

***

### totalMax

> `readonly` **totalMax**: [`TotalRangeDetails`](../wiki/ships.Interface.TotalRangeDetails)

Defined in: [src/ships/build-metrics.ts:370](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L370)

Summed range and jump count on one jump's fuel, empty hold.

***

### totalUnladen

> `readonly` **totalUnladen**: [`TotalRangeDetails`](../wiki/ships.Interface.TotalRangeDetails)

Defined in: [src/ships/build-metrics.ts:372](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L372)

Summed range and jump count on one full tank, empty hold.

***

### unladen

> `readonly` **unladen**: `number`

Defined in: [src/ships/build-metrics.ts:366](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/build-metrics.ts#L366)

Single jump on a full tank with an empty hold.
