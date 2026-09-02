[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BuildMass

# Interface: BuildMass

Defined in: [src/ships/build-metrics.ts:277](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/build-metrics.ts#L277)

What an assembled build weighs, broken down the way [BuildMetrics.buildMass](../wiki/ships.Class.BuildMetrics#buildmass)
weighs it. Every figure is in tonnes.

## Remarks

The mass counterpart of [BuildCredits](../wiki/ships.Interface.BuildCredits), and the same split: what the bare hull
contributes, what the fit adds, and the total. `fuel` and `cargo` are the chosen load
on top of that, so `total` is the mass the jump and mobility calculations run on.

## Properties

### cargo

> `readonly` **cargo**: `number`

Defined in: [src/ships/build-metrics.ts:307](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/build-metrics.ts#L307)

Cargo counted, in tonnes. Defaults to an empty hold.

***

### fuel

> `readonly` **fuel**: `number`

Defined in: [src/ships/build-metrics.ts:305](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/build-metrics.ts#L305)

Main-tank fuel counted, in tonnes. Defaults to a full main tank.

***

### hull

> `readonly` **hull**: `number`

Defined in: [src/ships/build-metrics.ts:279](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/build-metrics.ts#L279)

Bare hull mass — the [hullMass](../wiki/ships.Interface.Ship#hullmass) of the hull being flown.

***

### modules

> `readonly` **modules**: `number`

Defined in: [src/ships/build-metrics.ts:291](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/build-metrics.ts#L291)

Every fitted module's post-engineering mass, summed.

#### Remarks

Lightweight blueprints are already folded in, and the cargo hatch weighs nothing.
A fitted record with no mass at all contributes `0` rather than making the total
unavailable — mass is the one figure no article can be missing (see
[ShipLoadout.unladenMass](../wiki/ships.Class.ShipLoadout#unladenmass)),
which is why there is no `unpriced` counterpart to [BuildCredits.unpriced](../wiki/ships.Interface.BuildCredits#unpriced)
here.

***

### total

> `readonly` **total**: `number`

Defined in: [src/ships/build-metrics.ts:309](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/build-metrics.ts#L309)

`unladen + fuel + cargo`: what the ship weighs at the chosen load.

***

### unladen

> `readonly` **unladen**: `number`

Defined in: [src/ships/build-metrics.ts:303](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/build-metrics.ts#L303)

The ship with an empty tank and no cargo —
[ShipLoadout.unladenMass](../wiki/ships.Class.ShipLoadout#unladenmass).

#### Remarks

`hull` and `modules` are always computed from the hull record and the current
fit, while this is the build's own unladen mass, which for an unedited import is
the figure the **capture** stated. The two agree on anything assembled here; where
a capture disagrees with the catalogues, this is the one the jump and mobility
calculations use and the decomposition is what the catalogues say it is made of.
