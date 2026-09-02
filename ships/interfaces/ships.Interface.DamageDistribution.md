[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageDistribution

# Interface: DamageDistribution

Defined in: [src/ships/modules.ts:162](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/modules.ts#L162)

How a weapon's damage splits across the damage types, as fractions of one shot.

## Remarks

The conventional shares — [kinetic](#kinetic),
[thermal](#thermal),
[explosive](#explosive),
[absolute](#absolute), and any
[unclassified](#unclassified) share — partition the damage and sum to
`1`; a type a weapon does not deal is absent rather than `0`. Kinetic, thermal and
explosive damage meet the defender's resistance of the same name. No shield or hull
resistance reduces absolute damage; the type and mitigation of unclassified damage
are not established by in-game verification.

[antiXeno](#antixeno) is different: it **overlays** the
conventional split instead of partitioning it, flagging the portion that is effective
against Thargoid targets. It is expressed relative to conventional damage and can
exceed `1`, so a distribution's values can sum past `1`.

## Properties

### absolute?

> `readonly` `optional` **absolute?**: `number`

Defined in: [src/ships/modules.ts:170](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/modules.ts#L170)

Absolute share — damage no resistance reduces — of one shot's damage, `0`–`1`.

***

### antiXeno?

> `readonly` `optional` **antiXeno?**: `number`

Defined in: [src/ships/modules.ts:177](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/modules.ts#L177)

Anti-xeno ratio: the amount effective against Thargoids divided by conventional
damage. Non-negative and potentially greater than `1`; see the type's remarks.

***

### explosive?

> `readonly` `optional` **explosive?**: `number`

Defined in: [src/ships/modules.ts:168](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/modules.ts#L168)

Explosive share of one shot's damage, `0`–`1`.

***

### kinetic?

> `readonly` `optional` **kinetic?**: `number`

Defined in: [src/ships/modules.ts:164](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/modules.ts#L164)

Kinetic share of one shot's damage, `0`–`1`.

***

### thermal?

> `readonly` `optional` **thermal?**: `number`

Defined in: [src/ships/modules.ts:166](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/modules.ts#L166)

Thermal share of one shot's damage, `0`–`1`.

***

### unclassified?

> `readonly` `optional` **unclassified?**: `number`

Defined in: [src/ships/modules.ts:172](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/ships/modules.ts#L172)

Share unclassified by in-game verification, `0`–`1`.
