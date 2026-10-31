[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / OVERHEAT\_HEAT\_LEVEL

# Variable: OVERHEAT\_HEAT\_LEVEL

> `const` **OVERHEAT\_HEAT\_LEVEL**: `1.5` = `1.5`

Defined in: [src/ships/heat.ts:81](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/heat.ts#L81)

The heat level the cockpit gauge shows as `100%` — where a ship starts to cook.

## Remarks

Heat level `1` is where the hull's dissipation stops rising, and the gauge reads
two thirds there. Everything in [HeatState](../wiki/ships.Interface.HeatState) is reported both ways:
[HeatState.heatLevel](../wiki/ships.Interface.HeatState#heatlevel) in model units and [HeatState.gauge](../wiki/ships.Interface.HeatState#gauge) as the
fraction the game displays.
