[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / heatLevelAtTime

# Function: heatLevelAtTime()

> **heatLevelAtTime**(`params`): `number`

Defined in: [src/ships/heat.ts:333](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/ships/heat.ts#L333)

The heat level a build reaches after holding a thermal load for a while.

## Parameters

### params

The hull's two heat stats, the load, and where the ship starts from.

#### heatCapacity

`number`

The hull's heat capacity.

#### heatDissipation

`number`

The hull's maximum heat dissipation, per second.

#### seconds

`number`

How long the load is held, in seconds.

#### startLevel

`number`

The heat level the ship starts at.

#### thermalLoad

`number`

The thermal load being generated, per second.

## Returns

`number`

The heat level after `seconds`, in the same model units as
[equilibriumHeatLevel](../wiki/ships.Function.equilibriumHeatLevel).

## Throws

If any figure is not a finite non-negative number, or
`heatCapacity` is `0`.

## Example

```ts
import { heatLevelAtTime } from '@elite-dangerous-almanac/core/ships/heat';

// An Anaconda firing a load its hull cannot shed, from a cold-ish start.
heatLevelAtTime({
  heatCapacity: 334, heatDissipation: 67.15, thermalLoad: 90, startLevel: 0.5, seconds: 10,
}); // -> 1.4355…  ten seconds in, and past heat level 1
```
