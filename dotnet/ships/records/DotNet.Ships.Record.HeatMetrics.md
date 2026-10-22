[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / HeatMetrics

# Record: HeatMetrics

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Heat.cs:119](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/dotnet/src/EliteDangerousAlmanac/Ships/Heat.cs#L119)

A build's heat: what the plant and the hull make of each other, and what the build runs at stowed, flying, jumping and firing.

## Constructors

### new HeatMetrics()

> **new HeatMetrics**(`HeatEfficiency`, `HullHeatCapacity`, `HullHeatDissipation`, `Idle`, `Thrusters`, `FsdCharging`, `FiringSustained`, `FiringDrained`)

#### Parameters

##### HeatEfficiency

`double`

The fitted plant's heat efficiency, post-engineering.

##### HullHeatCapacity

`double`

The hull's heat capacity, which is its thermal inertia.

##### HullHeatDissipation

`double`

The hull's largest heat dissipation, per second.

##### Idle

[`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

Hardpoints stowed and throttle closed: what a ship sits at doing nothing.

##### Thrusters

[`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

Stowed and flat out: the idle load plus the thrusters at top speed.

##### FsdCharging

[`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

Charging a jump: the flying load plus the drive's spool-up.

##### FiringSustained

[`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

Hardpoints out and every enabled weapon firing continuously, reloads folded in, with the weapons capacitor keeping up.

##### FiringDrained

[`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

The same with the weapons capacitor drained, which is the alpha-strike case, where each weapon makes five times its thermal load.

## Properties

### FiringDrained

> **FiringDrained**: [`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

The same with the weapons capacitor drained, which is the alpha-strike case, where each weapon makes five times its thermal load.

### FiringSustained

> **FiringSustained**: [`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

Hardpoints out and every enabled weapon firing continuously, reloads folded in, with the weapons capacitor keeping up.

### FsdCharging

> **FsdCharging**: [`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

Charging a jump: the flying load plus the drive's spool-up.

### HeatEfficiency

> **HeatEfficiency**: `double`

The fitted plant's heat efficiency, post-engineering.

### HullHeatCapacity

> **HullHeatCapacity**: `double`

The hull's heat capacity, which is its thermal inertia.

### HullHeatDissipation

> **HullHeatDissipation**: `double`

The hull's largest heat dissipation, per second.

### Idle

> **Idle**: [`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

Hardpoints stowed and throttle closed: what a ship sits at doing nothing.

### Thrusters

> **Thrusters**: [`HeatState`](../wiki/DotNet.Ships.Record.HeatState)

Stowed and flat out: the idle load plus the thrusters at top speed.
