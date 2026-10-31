[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / MobilityInput

# Interface: MobilityInput

Defined in: [src/ships/mobility.ts:49](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L49)

Everything [mobilityMetrics](../wiki/ships.Function.mobilityMetrics) needs about one loaded ship.

## Extended by

- [`MobilityCapacitorInput`](../wiki/ships.Interface.MobilityCapacitorInput)

## Properties

### boost

> `readonly` **boost**: `number`

Defined in: [src/ships/mobility.ts:55](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L55)

Finite non-negative hull boost speed at the thruster curve's `1` multiplier, in m/s.

***

### mass

> `readonly` **mass**: `number`

Defined in: [src/ships/mobility.ts:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L69)

Finite non-negative loaded mass — hull, modules, fuel and cargo — in tonnes.

***

### maximumSpeed

> `readonly` **maximumSpeed**: `number`

Defined in: [src/ships/mobility.ts:53](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L53)

Finite hull speed at multiplier `1` and four ENG pips, in m/s, at least [minimumSpeed](#minimumspeed).

***

### minimumSpeed

> `readonly` **minimumSpeed**: `number`

Defined in: [src/ships/mobility.ts:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L51)

Finite non-negative hull speed at multiplier `1` and zero ENG pips, in m/s.

***

### minPitch

> `readonly` **minPitch**: `number`

Defined in: [src/ships/mobility.ts:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L59)

Finite hull pitch rate at zero ENG pips, in °/s from `0` through [pitch](#pitch).

***

### minRoll

> `readonly` **minRoll**: `number`

Defined in: [src/ships/mobility.ts:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L63)

Finite hull roll rate at zero ENG pips, in °/s from `0` through [roll](#roll).

***

### minYaw

> `readonly` **minYaw**: `number`

Defined in: [src/ships/mobility.ts:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L67)

Finite hull yaw rate at zero ENG pips, in °/s from `0` through [yaw](#yaw).

***

### pitch

> `readonly` **pitch**: `number`

Defined in: [src/ships/mobility.ts:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L57)

Finite non-negative pitch rate at multiplier `1` and four ENG pips, in °/s.

***

### roll

> `readonly` **roll**: `number`

Defined in: [src/ships/mobility.ts:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L61)

Finite non-negative roll rate at multiplier `1` and four ENG pips, in °/s.

***

### thrusters?

> `readonly` `optional` **thrusters?**: [`ThrusterParams`](../wiki/ships.Interface.ThrusterParams) \| `null`

Defined in: [src/ships/mobility.ts:71](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L71)

The fitted thrusters' post-engineering curve, or no curve when none are fitted.

***

### yaw

> `readonly` **yaw**: `number`

Defined in: [src/ships/mobility.ts:65](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/typescript/src/ships/mobility.ts#L65)

Finite non-negative yaw rate at multiplier `1` and four ENG pips, in °/s.
