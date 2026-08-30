[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / StandardLoadInputs

# Interface: StandardLoadInputs

Defined in: [src/ships/build-metrics.ts:171](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/build-metrics.ts#L171)

What a [StandardLoad](../wiki/ships.TypeAlias.StandardLoad) carries, and what the ship weighs carrying it.

## Properties

### cargo

> `readonly` **cargo**: `number`

Defined in: [src/ships/build-metrics.ts:175](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/build-metrics.ts#L175)

Cargo carried, in tonnes.

***

### fuel

> `readonly` **fuel**: `number`

Defined in: [src/ships/build-metrics.ts:173](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/build-metrics.ts#L173)

Main-tank fuel carried, in tonnes.

***

### mass

> `readonly` **mass**: `number`

Defined in: [src/ships/build-metrics.ts:194](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/build-metrics.ts#L194)

What the ship weighs at this load, in tonnes:
[unladenMass](../wiki/ships.Class.ShipLoadout#unladenmass) plus `fuel` plus
`cargo`.

#### Remarks

This is the mass the jump and mobility calculations run on, so it is the figure
to show beside them rather than one reassembled by the caller. The reserve tank
is **not** in it: the game's statistics panel counts the reserve in the current
mass it displays, and neither calculation here does — see
[BuildMetrics.mobilityMetricsResult](../wiki/ships.Class.BuildMetrics#mobilitymetricsresult). Add
[FuelCapacity.reserve](../wiki/ships.Interface.FuelCapacity#reserve) to
match the panel.

The extra `fuel` and `cargo` are the load a screen labels; the mass is what they
add up to, and passing the whole value back into [BuildMetrics.jumpRange](../wiki/ships.Class.BuildMetrics#jumprange) or
[BuildMetrics.mobilityMetricsResult](../wiki/ships.Class.BuildMetrics#mobilitymetricsresult) is unaffected by its presence.
