[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / PreEngineeredVariant

# Interface: PreEngineeredVariant

Defined in: [src/ships/pre-engineered.ts:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L86)

One pre-engineered module variant — a pairing of a stock module with the engineering
identity it ships with, not a module in its own right.

## Properties

### acquisition

> `readonly` **acquisition**: [`PreEngineeredAcquisition`](../wiki/ships.TypeAlias.PreEngineeredAcquisition)

Defined in: [src/ships/pre-engineered.ts:119](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L119)

Where the variant comes from.

***

### blueprintSymbol

> `readonly` **blueprintSymbol**: `string`

Defined in: [src/ships/pre-engineered.ts:109](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L109)

The Frontier id written in `Engineering.BlueprintName`, e.g. `"RailGun_LongShot"`
or `"Decorative_Red"`.

#### Remarks

Most ids join to `BLUEPRINTS`. A festive `Decorative_*` id does not, because it
identifies a fixed reward article rather than a recipe a player can apply.
On any reward variant the id **identifies** the article rather than reproducing it.
Alongside its blueprint and effect, a reward carries hand-set modifier overrides no
blueprint grants — that is what makes it a reward rather than a shortcut — so
rolling this recipe to this `grade` does not
arrive at the same module, and `getBlueprintCost` (in `ships/blueprint-costs`)
against it prices ordinary engineering rather than the reward. Read `modifiers`
for what the article actually carries.

***

### damageDistribution?

> `readonly` `optional` **damageDistribution?**: [`DamageDistribution`](../wiki/ships.Interface.DamageDistribution)

Defined in: [src/ships/pre-engineered.ts:142](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L142)

The fixed damage-type shares the variant arrives with.

***

### engineeringLocked?

> `readonly` `optional` **engineeringLocked?**: `true`

Defined in: [src/ships/pre-engineered.ts:129](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L129)

Whether the article is final and accepts no further engineering.

#### Remarks

Present as `true` on the final pre-engineered Guardian, Enzyme and AX weapons.
Neither a blueprint nor an experimental effect may be applied to these articles,
and their baked engineering cannot be removed. Absence means this catalogue does
not lock further engineering.

***

### experimentalEffectSymbol?

> `readonly` `optional` **experimentalEffectSymbol?**: `string`

Defined in: [src/ships/pre-engineered.ts:117](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L117)

The experimental effect's Frontier symbol, e.g.
`"special_feedback_cascade_cooled"`. Joins to `EXPERIMENTAL_EFFECTS`. Absent when
the variant carries none.

***

### grade

> `readonly` **grade**: `number`

Defined in: [src/ships/pre-engineered.ts:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L111)

The engineering grade already applied (1–5).

***

### mercCoinCost?

> `readonly` `optional` **mercCoinCost?**: `number`

Defined in: [src/ships/pre-engineered.ts:140](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L140)

The shop price in Merc Coin. Present only on `mercenary` rows — the other routes
are not bought with a currency. Merc Coin has no credit equivalent, which is why
this is separate from the credit `cost` a module carries.

#### Remarks

The purchase alone. Engineering the article above the `grade` it is sold at costs
further Merc Coin per roll, reported as `mercCoins` by
[getBlueprintCost](../wiki/ships.blueprint-costs.Function.getBlueprintCost).

***

### modifiers?

> `readonly` `optional` **modifiers?**: readonly [`PreEngineeredModifier`](../wiki/ships.Interface.PreEngineeredModifier)[]

Defined in: [src/ships/pre-engineered.ts:148](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L148)

The hand-set stat block the variant arrives with, sorted by `label`.

Every catalogued variant carries this block.

***

### name

> `readonly` **name**: `string`

Defined in: [src/ships/pre-engineered.ts:93](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L93)

The variant's display name. Festive rows include their colour so variants of the
same launcher remain distinct.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/pre-engineered.ts:88](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/ships/pre-engineered.ts#L88)

The base module's symbol, e.g. `"Hpt_Railgun_Fixed_Medium"`. Joins to the module catalogues.
