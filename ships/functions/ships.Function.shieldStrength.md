[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / shieldStrength

# Function: shieldStrength()

> **shieldStrength**(`hullMass`, `baseShieldStrength`, `generator`, `boostMultiplier?`): `number`

Defined in: [src/ships/shields.ts:300](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/shields.ts#L300)

A build's shield strength, in megajoules.

## Parameters

### hullMass

`number`

The **hull's** mass, in tonnes.

### baseShieldStrength

`number`

The hull's base shield strength, in megajoules.

### generator

[`ShieldGeneratorParams`](../wiki/ships.Interface.ShieldGeneratorParams)

The fitted generator, post-engineering.

### boostMultiplier?

`number` = `1`

The boosters' combined multiplier — `1 + Σ shieldBoost`.
Defaults to `1` (no boosters).

## Returns

`number`

The shield's megajoules, before any Guardian reinforcement addition. `0` for a
hull past the generator's `maxMass`, and `0` for a generator whose record is missing
part of its curve — see [shieldMassCurveMultiplier](../wiki/ships.Function.shieldMassCurveMultiplier).

## Throws

If `hullMass` is not a finite number of zero or more, or the
generator carries a complete but non-physical curve — the contract
[shieldMassCurveMultiplier](../wiki/ships.Function.shieldMassCurveMultiplier) documents, reported as `shieldStrength`.
