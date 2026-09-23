[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / powerBudget

# Function: powerBudget()

> **powerBudget**(`available`, `consumers`): [`PowerBudget`](../wiki/ships.Interface.PowerBudget)

Defined in: [src/ships/power.ts:184](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/typescript/src/ships/power.ts#L184)

Work out a build's power budget: what the plant makes, what the modules draw
retracted and deployed, and which priority groups survive.

## Parameters

### available

`number`

Power the plant generates, in megawatts (`0` when no plant is
fitted — every group then reads as unpowered). Must be finite and non-negative.

### consumers

readonly [`PowerConsumer`](../wiki/ships.Interface.PowerConsumer)[]

Power consumers to include. Modules with `enabled: false` are
skipped from totals; the rest fall into their [priority](../wiki/ships.Interface.PowerConsumer#priority)
group. [BuildMetrics.powerBudget](../wiki/ships.Class.BuildMetrics#powerbudget) omits passive and zero-draw fittings.

## Returns

[`PowerBudget`](../wiki/ships.Interface.PowerBudget)

The [PowerBudget](../wiki/ships.Interface.PowerBudget).

## Throws

If `available` or any consumer's `draw` is not a finite
non-negative number.

## Remarks

A group that draws *exactly* the power available stays online, matching the game —
only going over shuts anything down.

## Example

```ts
import { powerBudget } from '@elite-dangerous-almanac/core/ships/power';

const budget = powerBudget(4.8, [
  { draw: 3.0, priority: 1 },
  { draw: 2.0, priority: 4 },  // over budget: this group goes dark
]);
budget.withinBudget;               // -> false
budget.bands[3]?.poweredDeployed;  // -> false
budget.bands[0]?.poweredDeployed;  // -> true (priority 1 keeps its power)
```
