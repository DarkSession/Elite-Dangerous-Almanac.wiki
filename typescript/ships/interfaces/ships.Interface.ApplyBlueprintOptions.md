[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ApplyBlueprintOptions

# Interface: ApplyBlueprintOptions

Defined in: [src/ships/ship-loadout.ts:272](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/ship-loadout.ts#L272)

Options for [ShipLoadout.applyBlueprint](../wiki/ships.Class.ShipLoadout#applyblueprint).

## Properties

### experimentalEffectSymbol?

> `readonly` `optional` **experimentalEffectSymbol?**: `string`

Defined in: [src/ships/ship-loadout.ts:282](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/ship-loadout.ts#L282)

The experimental (special) effect's Frontier symbol, if any.

***

### grade

> `readonly` **grade**: `number`

Defined in: [src/ships/ship-loadout.ts:274](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/ship-loadout.ts#L274)

The blueprint grade, `1`–`5`.

***

### quality?

> `readonly` `optional` **quality?**: `number`

Defined in: [src/ships/ship-loadout.ts:280](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/typescript/src/ships/ship-loadout.ts#L280)

The engineering system's shared quality roll, `0`–`1`. Defaults to `1`
(best roll). A legacy-engineered module's independently advanced attributes cannot be
reconstructed from its single reported quality; import its stated modifiers instead.
