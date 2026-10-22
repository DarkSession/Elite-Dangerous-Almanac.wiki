[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / JumpRangeSummary

# Interface: JumpRangeSummary

Defined in: [src/ships/build-metrics.ts:360](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/build-metrics.ts#L360)

A build's jump ranges at the loads that matter. The three single-jump values and
each total result's `range` are in light-years.

## Properties

### laden

> `readonly` **laden**: `number`

Defined in: [src/ships/build-metrics.ts:369](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/build-metrics.ts#L369)

Single jump on a full tank with a full hold.

***

### max

> `readonly` **max**: `number`

Defined in: [src/ships/build-metrics.ts:365](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/build-metrics.ts#L365)

Best single jump: no cargo, and only one jump's fuel aboard — the figure the game
and EDSY label "maximum jump range".

***

### totalLaden

> `readonly` **totalLaden**: [`TotalRangeDetails`](../wiki/ships.Interface.TotalRangeDetails)

Defined in: [src/ships/build-metrics.ts:375](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/build-metrics.ts#L375)

Summed range and jump count on one full tank, full hold.

***

### totalMax

> `readonly` **totalMax**: [`TotalRangeDetails`](../wiki/ships.Interface.TotalRangeDetails)

Defined in: [src/ships/build-metrics.ts:371](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/build-metrics.ts#L371)

Summed range and jump count on one jump's fuel, empty hold.

***

### totalUnladen

> `readonly` **totalUnladen**: [`TotalRangeDetails`](../wiki/ships.Interface.TotalRangeDetails)

Defined in: [src/ships/build-metrics.ts:373](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/build-metrics.ts#L373)

Summed range and jump count on one full tank, empty hold.

***

### unladen

> `readonly` **unladen**: `number`

Defined in: [src/ships/build-metrics.ts:367](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/ships/build-metrics.ts#L367)

Single jump on a full tank with an empty hold.
