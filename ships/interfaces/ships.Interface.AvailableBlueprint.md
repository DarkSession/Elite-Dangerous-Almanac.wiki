[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / AvailableBlueprint

# Interface: AvailableBlueprint

Defined in: [src/ships/ship-loadout.ts:404](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/ship-loadout.ts#L404)

A blueprint candidate for a module symbol, with its grades and availability route.

## Properties

### blueprintSymbol

> `readonly` **blueprintSymbol**: `string`

Defined in: [src/ships/ship-loadout.ts:406](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/ship-loadout.ts#L406)

The blueprint's Frontier symbol, e.g. `"FSD_LongRange"`.

***

### grades

> `readonly` **grades**: readonly `number`[]

Defined in: [src/ships/ship-loadout.ts:408](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/ship-loadout.ts#L408)

The grades the blueprint offers, ascending (e.g. `[1, 2, 3, 4, 5]`).

***

### route

> `readonly` **route**: `"mercenary"` \| `"ordinary"`

Defined in: [src/ships/ship-loadout.ts:419](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/ship-loadout.ts#L419)

Why the recipe is listed: `'ordinary'` for the stock module's engineering menu,
or `'mercenary'` for a bespoke recipe attached to a Mercenary purchase.

#### Remarks

A Mercenary article shares its module symbol with the stock article. Its bespoke
blueprint is nevertheless available only through that purchase, so a fitted module
carrying the blueprint identifies the article even after a later grade upgrade.
`'mercenary'` means the recipe requires that purchase route.
