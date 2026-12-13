[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / HeatMetrics

# Interface: HeatMetrics

Defined in: [src/ships/heat.ts:216](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/heat.ts#L216)

A build's heat: what the plant and the hull make of each other, and what the build
runs at stowed, flying, jumping and firing.

## Remarks

Frozen — nested records and lists included — so a result can be held, cached and
shared without a defensive copy. Derive a changed figure with a spread rather than
by assigning into one.

## Properties

### firingDrained

> `readonly` **firingDrained**: [`HeatState`](../wiki/ships.Interface.HeatState)

Defined in: [src/ships/heat.ts:238](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/heat.ts#L238)

The same with the weapons capacitor drained — the alpha-strike case, where each
weapon makes five times its thermal load.

***

### firingSustained

> `readonly` **firingSustained**: [`HeatState`](../wiki/ships.Interface.HeatState)

Defined in: [src/ships/heat.ts:233](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/heat.ts#L233)

Hardpoints out and every enabled weapon firing continuously, reloads folded in,
with the weapons capacitor keeping up.

***

### fsdCharging

> `readonly` **fsdCharging**: [`HeatState`](../wiki/ships.Interface.HeatState)

Defined in: [src/ships/heat.ts:228](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/heat.ts#L228)

Charging a jump: [thrusters](#thrusters) plus the frame shift drive's spool-up.

***

### heatEfficiency

> `readonly` **heatEfficiency**: `number`

Defined in: [src/ships/heat.ts:218](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/heat.ts#L218)

The fitted plant's heat efficiency, post-engineering.

***

### hullHeatCapacity

> `readonly` **hullHeatCapacity**: `number`

Defined in: [src/ships/heat.ts:220](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/heat.ts#L220)

The hull's heat capacity — its thermal inertia.

***

### hullHeatDissipation

> `readonly` **hullHeatDissipation**: `number`

Defined in: [src/ships/heat.ts:222](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/heat.ts#L222)

The hull's maximum heat dissipation, in thermal-load units per second.

***

### idle

> `readonly` **idle**: [`HeatState`](../wiki/ships.Interface.HeatState)

Defined in: [src/ships/heat.ts:224](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/heat.ts#L224)

Hardpoints stowed, throttle closed — the figure a ship sits at doing nothing.

***

### thrusters

> `readonly` **thrusters**: [`HeatState`](../wiki/ships.Interface.HeatState)

Defined in: [src/ships/heat.ts:226](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/heat.ts#L226)

Stowed and flat out: [idle](#idle) plus the thrusters at top speed.
