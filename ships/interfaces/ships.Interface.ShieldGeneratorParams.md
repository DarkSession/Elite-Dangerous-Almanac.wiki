[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ShieldGeneratorParams

# Interface: ShieldGeneratorParams

Defined in: [src/ships/shields.ts:77](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/shields.ts#L77)

The shield generator constants a strength calculation needs — all post-engineering.

## Remarks

An [OutfittingModule](../wiki/ships.Interface.OutfittingModule) record satisfies this as-is, so a catalogue entry can be
passed straight in — the six curve fields and the resistances are exactly what a
generator's record carries. `optMultiplier` is what a Reinforced/Thermic blueprint
moves. Every field is optional because the type accepts those records; a generator
**missing** any of the six curve fields cannot be placed on the curve at all, and
raises no shield ([shieldMassCurveMultiplier](../wiki/ships.Function.shieldMassCurveMultiplier) returns `0`).

A generator that carries all six is held to the curve's shape: every value finite and
non-negative, masses strictly ordered `minMass < optMass < maxMass` (or all equal, for
a constant curve), multipliers strictly ordered
`minMultiplier < optMultiplier < maxMultiplier` (or all equal), and equal multipliers
wherever the masses are all equal. Anything else is a `RangeError` rather than a
plausible-looking number.

## Extends

- [`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams)

## Properties

### causticResistance?

> `readonly` `optional` **causticResistance?**: `number`

Defined in: [src/ships/resistances.ts:94](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/resistances.ts#L94)

Caustic resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`causticResistance`](../wiki/ships.Interface.DamageResistanceParams#causticresistance)

***

### explosiveResistance?

> `readonly` `optional` **explosiveResistance?**: `number`

Defined in: [src/ships/resistances.ts:92](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/resistances.ts#L92)

Explosive resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`explosiveResistance`](../wiki/ships.Interface.DamageResistanceParams#explosiveresistance)

***

### kineticResistance?

> `readonly` `optional` **kineticResistance?**: `number`

Defined in: [src/ships/resistances.ts:88](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/resistances.ts#L88)

Kinetic resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`kineticResistance`](../wiki/ships.Interface.DamageResistanceParams#kineticresistance)

***

### maxMass?

> `readonly` `optional` **maxMass?**: `number`

Defined in: [src/ships/shields.ts:83](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/shields.ts#L83)

Hull mass beyond which the generator cannot raise a shield, in tonnes.

***

### maxMultiplier?

> `readonly` `optional` **maxMultiplier?**: `number`

Defined in: [src/ships/shields.ts:89](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/shields.ts#L89)

Maximum strength multiplier, reached at `minMass` (the lightest hull).

***

### minMass?

> `readonly` `optional` **minMass?**: `number`

Defined in: [src/ships/shields.ts:79](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/shields.ts#L79)

Hull mass at which the generator performs at `maxMultiplier`, in tonnes.

***

### minMultiplier?

> `readonly` `optional` **minMultiplier?**: `number`

Defined in: [src/ships/shields.ts:85](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/shields.ts#L85)

Minimum strength multiplier, reached at `maxMass` (the heaviest hull).

***

### optMass?

> `readonly` `optional` **optMass?**: `number`

Defined in: [src/ships/shields.ts:81](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/shields.ts#L81)

Hull mass at which the generator performs to spec, in tonnes.

***

### optMultiplier?

> `readonly` `optional` **optMultiplier?**: `number`

Defined in: [src/ships/shields.ts:87](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/shields.ts#L87)

Strength multiplier at `optMass`.

***

### thermalResistance?

> `readonly` `optional` **thermalResistance?**: `number`

Defined in: [src/ships/resistances.ts:90](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/resistances.ts#L90)

Thermal resistance, as a fraction (negative is a weakness). Defaults to `0`.

#### Inherited from

[`DamageResistanceParams`](../wiki/ships.Interface.DamageResistanceParams).[`thermalResistance`](../wiki/ships.Interface.DamageResistanceParams#thermalresistance)
