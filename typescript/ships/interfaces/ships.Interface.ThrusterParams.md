[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ThrusterParams

# Interface: ThrusterParams

Defined in: [src/ships/mobility.ts:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/mobility.ts#L41)

A fitted thruster's post-engineering mass curves.

## Extends

- [`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams)

## Properties

### maxMass

> `readonly` **maxMass**: `number`

Defined in: [src/ships/mobility.ts:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/mobility.ts#L31)

Finite non-negative maximum loaded mass the thrusters can move, in tonnes.

#### Inherited from

[`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams).[`maxMass`](../wiki/ships.Interface.ThrusterCurveParams#maxmass)

***

### maxMultiplier

> `readonly` **maxMultiplier**: `number`

Defined in: [src/ships/mobility.ts:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/mobility.ts#L37)

Finite non-negative performance multiplier at [minMass](#minmass).

#### Inherited from

[`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams).[`maxMultiplier`](../wiki/ships.Interface.ThrusterCurveParams#maxmultiplier)

***

### minMass

> `readonly` **minMass**: `number`

Defined in: [src/ships/mobility.ts:27](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/mobility.ts#L27)

Finite non-negative loaded mass at which performance reaches [maxMultiplier](#maxmultiplier), in tonnes.

#### Inherited from

[`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams).[`minMass`](../wiki/ships.Interface.ThrusterCurveParams#minmass)

***

### minMultiplier

> `readonly` **minMultiplier**: `number`

Defined in: [src/ships/mobility.ts:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/mobility.ts#L33)

Finite non-negative performance multiplier at [maxMass](#maxmass).

#### Inherited from

[`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams).[`minMultiplier`](../wiki/ships.Interface.ThrusterCurveParams#minmultiplier)

***

### optMass

> `readonly` **optMass**: `number`

Defined in: [src/ships/mobility.ts:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/mobility.ts#L29)

Finite non-negative loaded mass at which performance is exactly [optMultiplier](#optmultiplier), in tonnes.

#### Inherited from

[`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams).[`optMass`](../wiki/ships.Interface.ThrusterCurveParams#optmass)

***

### optMultiplier

> `readonly` **optMultiplier**: `number`

Defined in: [src/ships/mobility.ts:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/mobility.ts#L35)

Finite non-negative performance multiplier at [optMass](#optmass).

#### Inherited from

[`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams).[`optMultiplier`](../wiki/ships.Interface.ThrusterCurveParams#optmultiplier)

***

### rotationCurve?

> `readonly` `optional` **rotationCurve?**: [`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams)

Defined in: [src/ships/mobility.ts:45](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/mobility.ts#L45)

Optional pitch/roll/yaw curve; enhanced-performance thrusters differ from speed.

***

### speedCurve?

> `readonly` `optional` **speedCurve?**: [`ThrusterCurveParams`](../wiki/ships.Interface.ThrusterCurveParams)

Defined in: [src/ships/mobility.ts:43](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/ships/mobility.ts#L43)

Optional speed/boost curve; enhanced-performance thrusters differ from handling.
