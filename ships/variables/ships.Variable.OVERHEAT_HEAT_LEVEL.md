[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / OVERHEAT\_HEAT\_LEVEL

# Variable: OVERHEAT\_HEAT\_LEVEL

> `const` **OVERHEAT\_HEAT\_LEVEL**: `1.5` = `1.5`

Defined in: [src/ships/heat.ts:81](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/heat.ts#L81)

The heat level the cockpit gauge shows as `100%` — where a ship starts to cook.

## Remarks

Heat level `1` is where the hull's dissipation stops rising, and the gauge reads
two thirds there. Everything in [HeatState](../wiki/ships.Interface.HeatState) is reported both ways:
[HeatState.heatLevel](../wiki/ships.Interface.HeatState#heatlevel) in model units and [HeatState.gauge](../wiki/ships.Interface.HeatState#gauge) as the
fraction the game displays.
