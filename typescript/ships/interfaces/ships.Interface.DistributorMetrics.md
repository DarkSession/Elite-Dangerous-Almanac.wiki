[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DistributorMetrics

# Interface: DistributorMetrics

Defined in: [src/ships/distributor.ts:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/ships/distributor.ts#L72)

All three capacitor figures for one power distributor and pip allocation.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### engines

> `readonly` **engines**: [`DistributorCapacitorMetrics`](../wiki/ships.Interface.DistributorCapacitorMetrics)

Defined in: [src/ships/distributor.ts:76](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/ships/distributor.ts#L76)

ENG-capacitor capacity and recharge.

***

### pips

> `readonly` **pips**: [`DistributorPips`](../wiki/ships.Interface.DistributorPips)

Defined in: [src/ships/distributor.ts:80](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/ships/distributor.ts#L80)

Pip allocation used to calculate the three recharge rates.

***

### systems

> `readonly` **systems**: [`DistributorCapacitorMetrics`](../wiki/ships.Interface.DistributorCapacitorMetrics)

Defined in: [src/ships/distributor.ts:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/ships/distributor.ts#L74)

SYS-capacitor capacity and recharge.

***

### weapons

> `readonly` **weapons**: [`DistributorCapacitorMetrics`](../wiki/ships.Interface.DistributorCapacitorMetrics)

Defined in: [src/ships/distributor.ts:78](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/typescript/src/ships/distributor.ts#L78)

WEP-capacitor capacity and recharge.
