[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / MobilityCapacitorInput

# Interface: MobilityCapacitorInput

Defined in: [src/ships/mobility-capacitor.ts:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility-capacitor.ts#L35)

Everything [mobilityCapacitorMetrics](../wiki/ships.Function.mobilityCapacitorMetrics) needs about one loaded ship.

## Extends

- [`MobilityInput`](../wiki/ships.Interface.MobilityInput)

## Properties

### boost

> `readonly` **boost**: `number`

Defined in: [src/ships/mobility.ts:55](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L55)

Finite non-negative hull boost speed at the thruster curve's `1` multiplier, in m/s.

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`boost`](../wiki/ships.Interface.MobilityInput#boost)

***

### enginesPips?

> `readonly` `optional` **enginesPips?**: `number`

Defined in: [src/ships/mobility-capacitor.ts:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility-capacitor.ts#L37)

Finite pips assigned to ENG, in `[0, 4]`. Fractional pips are accepted; defaults to `4`.

***

### mass

> `readonly` **mass**: `number`

Defined in: [src/ships/mobility.ts:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L69)

Finite non-negative loaded mass — hull, modules, fuel and cargo — in tonnes.

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`mass`](../wiki/ships.Interface.MobilityInput#mass)

***

### maximumSpeed

> `readonly` **maximumSpeed**: `number`

Defined in: [src/ships/mobility.ts:53](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L53)

Finite hull speed at multiplier `1` and four ENG pips, in m/s, at least [minimumSpeed](../wiki/ships.Interface.MobilityInput#minimumspeed).

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`maximumSpeed`](../wiki/ships.Interface.MobilityInput#maximumspeed)

***

### minimumSpeed

> `readonly` **minimumSpeed**: `number`

Defined in: [src/ships/mobility.ts:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L51)

Finite non-negative hull speed at multiplier `1` and zero ENG pips, in m/s.

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`minimumSpeed`](../wiki/ships.Interface.MobilityInput#minimumspeed)

***

### minPitch

> `readonly` **minPitch**: `number`

Defined in: [src/ships/mobility.ts:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L59)

Finite hull pitch rate at zero ENG pips, in °/s from `0` through [pitch](../wiki/ships.Interface.MobilityInput#pitch).

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`minPitch`](../wiki/ships.Interface.MobilityInput#minpitch)

***

### minRoll

> `readonly` **minRoll**: `number`

Defined in: [src/ships/mobility.ts:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L63)

Finite hull roll rate at zero ENG pips, in °/s from `0` through [roll](../wiki/ships.Interface.MobilityInput#roll).

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`minRoll`](../wiki/ships.Interface.MobilityInput#minroll)

***

### minYaw

> `readonly` **minYaw**: `number`

Defined in: [src/ships/mobility.ts:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L67)

Finite hull yaw rate at zero ENG pips, in °/s from `0` through [yaw](../wiki/ships.Interface.MobilityInput#yaw).

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`minYaw`](../wiki/ships.Interface.MobilityInput#minyaw)

***

### pitch

> `readonly` **pitch**: `number`

Defined in: [src/ships/mobility.ts:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L57)

Finite non-negative pitch rate at multiplier `1` and four ENG pips, in °/s.

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`pitch`](../wiki/ships.Interface.MobilityInput#pitch)

***

### roll

> `readonly` **roll**: `number`

Defined in: [src/ships/mobility.ts:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L61)

Finite non-negative roll rate at multiplier `1` and four ENG pips, in °/s.

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`roll`](../wiki/ships.Interface.MobilityInput#roll)

***

### thrusters?

> `readonly` `optional` **thrusters?**: [`ThrusterParams`](../wiki/ships.Interface.ThrusterParams) \| `null`

Defined in: [src/ships/mobility.ts:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L71)

The fitted thrusters' post-engineering curve, or no curve when none are fitted.

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`thrusters`](../wiki/ships.Interface.MobilityInput#thrusters)

***

### yaw

> `readonly` **yaw**: `number`

Defined in: [src/ships/mobility.ts:65](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/ships/mobility.ts#L65)

Finite non-negative yaw rate at multiplier `1` and four ENG pips, in °/s.

#### Inherited from

[`MobilityInput`](../wiki/ships.Interface.MobilityInput).[`yaw`](../wiki/ships.Interface.MobilityInput#yaw)
