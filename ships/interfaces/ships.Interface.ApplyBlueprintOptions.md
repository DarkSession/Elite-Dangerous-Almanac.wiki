[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ApplyBlueprintOptions

# Interface: ApplyBlueprintOptions

Defined in: [src/ships/ship-loadout.ts:271](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L271)

Options for [ShipLoadout.applyBlueprint](../wiki/ships.Class.ShipLoadout#applyblueprint).

## Properties

### experimentalEffectSymbol?

> `readonly` `optional` **experimentalEffectSymbol?**: `string`

Defined in: [src/ships/ship-loadout.ts:281](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L281)

The experimental (special) effect's Frontier symbol, if any.

***

### grade

> `readonly` **grade**: `number`

Defined in: [src/ships/ship-loadout.ts:273](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L273)

The blueprint grade, `1`–`5`.

***

### quality?

> `readonly` `optional` **quality?**: `number`

Defined in: [src/ships/ship-loadout.ts:279](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L279)

The engineering system's shared quality roll, `0`–`1`. Defaults to `1`
(best roll). A legacy-engineered module's independently advanced attributes cannot be
reconstructed from its single reported quality; import its stated modifiers instead.
