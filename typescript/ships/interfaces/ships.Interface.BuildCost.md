[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BuildCost

# Interface: BuildCost

Defined in: [src/ships/build-metrics.ts:246](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L246)

What an assembled build costs to own, in all three currencies the game charges for it.

Every figure prices the **current fit** from the catalogues rather than reporting what a
capture said was paid; for the latter read
[ShipLoadout.sourcePurchase](../wiki/ships.Class.ShipLoadout#sourcepurchase).

## Properties

### credits

> `readonly` **credits**: [`BuildCredits`](../wiki/ships.Interface.BuildCredits)

Defined in: [src/ships/build-metrics.ts:248](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L248)

Shop credits for the hull and its fitted modules.

***

### materials

> `readonly` **materials**: readonly [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[]

Defined in: [src/ships/build-metrics.ts:266](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L266)

What the build's blueprints and experimental effects consume, one entry per distinct
material, counts summed across modules.

Pre-engineered articles arrive engineered, so only what a player still has to roll on
top of one is charged. A fixed reward carries no craft recipe at all and contributes
nothing, and so does a modification whose recipe the catalogues do not price — a
capture may name a blueprint or effect no registry lists, and an unpriceable
modification is silently absent rather than reported the way
[BuildCredits.unpriced](../wiki/ships.Interface.BuildCredits#unpriced) reports an unpriceable module.

***

### mercCoins

> `readonly` **mercCoins**: `number`

Defined in: [src/ships/build-metrics.ts:254](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/ships/build-metrics.ts#L254)

Merc Coin billed by the build: every Mercenary article's shop price plus every
blueprint's currency cost, including ordinary engineering-menu recipes that charge it.
A Mercenary article's blueprint is charged only above the grade it was sold at.
