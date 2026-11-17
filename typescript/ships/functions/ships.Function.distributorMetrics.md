[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / distributorMetrics

# Function: distributorMetrics()

> **distributorMetrics**(`input`): [`DistributorMetrics`](../wiki/ships.Interface.DistributorMetrics)

Defined in: [src/ships/distributor.ts:122](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/distributor.ts#L122)

Calculate SYS, ENG and WEP recharge at one set of pip allocations.

## Parameters

### input

[`DistributorInput`](../wiki/ships.Interface.DistributorInput)

All three distributor capacities, their rated four-pip recharge
rates and the pips to model.

## Returns

[`DistributorMetrics`](../wiki/ships.Interface.DistributorMetrics)

Capacity, rated recharge and actual recharge for each capacitor, plus
the allocations used. Each omitted allocation defaults independently to `4`;
allocations are not required to sum to the six pips available in game so callers
can compare independent scenarios in one result.

## Throws

If a capacity or recharge is negative or non-finite, or a
pip allocation is outside `[0, 4]` or non-finite.

## Example

```ts
import { distributorMetrics } from '@elite-dangerous-almanac/core/ships/distributor';

distributorMetrics({
  systemsCapacity: 32,
  systemsRecharge: 3.2,
  enginesCapacity: 32,
  enginesRecharge: 3.2,
  weaponsCapacity: 48,
  weaponsRecharge: 4.8,
  systemsPips: 2,
  enginesPips: 2,
  weaponsPips: 2,
}).engines.rechargeRate; // -> 1.492… MJ/s
```
