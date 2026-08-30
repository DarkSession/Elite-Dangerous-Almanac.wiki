[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ApplyBlueprintOptions

# Interface: ApplyBlueprintOptions

Defined in: [src/ships/ship-loadout.ts:270](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/ship-loadout.ts#L270)

Options for [ShipLoadout.applyBlueprint](../wiki/ships.Class.ShipLoadout#applyblueprint).

## Properties

### experimentalEffectSymbol?

> `readonly` `optional` **experimentalEffectSymbol?**: `string`

Defined in: [src/ships/ship-loadout.ts:280](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/ship-loadout.ts#L280)

The experimental (special) effect's Frontier symbol, if any.

***

### grade

> `readonly` **grade**: `number`

Defined in: [src/ships/ship-loadout.ts:272](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/ship-loadout.ts#L272)

The blueprint grade, `1`–`5`.

***

### quality?

> `readonly` `optional` **quality?**: `number`

Defined in: [src/ships/ship-loadout.ts:278](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/ship-loadout.ts#L278)

The engineering system's shared quality roll, `0`–`1`. Defaults to `1`
(best roll). A legacy-engineered module's independently advanced attributes cannot be
reconstructed from its single reported quality; import its stated modifiers instead.
