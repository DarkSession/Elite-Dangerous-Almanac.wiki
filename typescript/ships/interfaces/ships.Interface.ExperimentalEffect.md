[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffect

# Interface: ExperimentalEffect

Defined in: [src/ships/engineering.ts:131](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/engineering.ts#L131)

One experimental (special) effect — the stat modifiers and qualitative behavior it
applies. An experimental effect is applied in one step, unlike a blueprint whose
grades are rolled up to.

## Properties

### damageDistribution?

> `readonly` `optional` **damageDistribution?**: [`DamageDistribution`](../wiki/ships.Interface.DamageDistribution)

Defined in: [src/ships/engineering.ts:152](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/engineering.ts#L152)

Fixed damage-type split produced by the effect, when it converts a weapon's damage.
Shares are fractions (`0.5` = 50%); absent types deal no damage after conversion.

***

### description?

> `readonly` `optional` **description?**: `string`

Defined in: [src/ships/engineering.ts:158](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/engineering.ts#L158)

A short human-readable note on what the effect does in game — present on effects
whose behavior is not fully captured by [ExperimentalEffect.modifiers](#modifiers)
(chiefly the qualitative weapon-combat effects with no numeric magnitude).

***

### modifiers

> `readonly` **modifiers**: readonly [`ExperimentalContribution`](../wiki/ships.Interface.ExperimentalContribution)[]

Defined in: [src/ships/engineering.ts:147](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/engineering.ts#L147)

The stat contributions this effect applies (feed to [computeModifiers](../wiki/ships.Function.computeModifiers)).

#### Remarks

May be **empty** for a purely qualitative effect — one whose game behavior is a
gameplay flag with no numeric magnitude the data exposes (e.g. Auto Loader
reloading while firing, Smart Rounds sparing untargeted ships). Such an effect
still carries a human-readable [ExperimentalEffect.description](#description).

A damage-type conversion is represented separately by
[ExperimentalEffect.damageDistribution](#damagedistribution), because a split is a nested record
rather than a scalar contribution.

***

### name

> `readonly` **name**: `string`

Defined in: [src/ships/engineering.ts:133](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/engineering.ts#L133)

The in-game display name, e.g. `"Mass Manager"`, `"Auto Loader"`.
