[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / AvailableBlueprint

# Interface: AvailableBlueprint

Defined in: [src/ships/ship-loadout.ts:405](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L405)

A blueprint candidate for a module symbol, with its grades and availability route.

## Properties

### blueprintSymbol

> `readonly` **blueprintSymbol**: `string`

Defined in: [src/ships/ship-loadout.ts:407](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L407)

The blueprint's Frontier symbol, e.g. `"FSD_LongRange"`.

***

### grades

> `readonly` **grades**: readonly `number`[]

Defined in: [src/ships/ship-loadout.ts:409](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L409)

The grades the blueprint offers, ascending (e.g. `[1, 2, 3, 4, 5]`).

***

### route

> `readonly` **route**: `"mercenary"` \| `"ordinary"`

Defined in: [src/ships/ship-loadout.ts:420](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L420)

Why the recipe is listed: `'ordinary'` for the stock module's engineering menu,
or `'mercenary'` for a bespoke recipe attached to a Mercenary purchase.

#### Remarks

A Mercenary article shares its module symbol with the stock article. Its bespoke
blueprint is nevertheless available only through that purchase, so a fitted module
carrying the blueprint identifies the article even after a later grade upgrade.
`'mercenary'` means the recipe requires that purchase route.
