[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / PreEngineeredModifier

# Interface: PreEngineeredModifier

Defined in: [src/ships/pre-engineered.ts:70](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/pre-engineered.ts#L70)

One hand-set stat change a pre-engineered variant arrives with.

Same vocabulary as a blueprint feature or experimental contribution: a journal
Modifier `label`, the `method` by which it applies, and its `value`. Unlike a
blueprint feature there is no `min`/`max` — a pre-engineered variant is a fixed
article, not a roll.

## Properties

### label

> `readonly` **label**: `string`

Defined in: [src/ships/pre-engineered.ts:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/pre-engineered.ts#L72)

Journal Modifier Label, e.g. `"PowerDraw"`, `"ArmourPenetration"`.

***

### method

> `readonly` **method**: `"multiplicative"` \| `"additive"` \| `"overwrite"`

Defined in: [src/ships/pre-engineered.ts:74](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/pre-engineered.ts#L74)

How the value applies to the base stat.

***

### value

> `readonly` **value**: `number`

Defined in: [src/ships/pre-engineered.ts:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/ships/pre-engineered.ts#L79)

The modifier value: a fraction for `multiplicative` (`0.5` is `+50%`), an absolute
delta for `additive`, and the replacement value for `overwrite`.
