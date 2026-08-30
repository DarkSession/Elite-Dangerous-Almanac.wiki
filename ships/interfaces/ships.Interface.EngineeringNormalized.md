[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringNormalized

# Interface: EngineeringNormalized

Defined in: [src/ships/ship-loadout.ts:351](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/ship-loadout.ts#L351)

Engineering state recomputed at completed quality.

## Properties

### kind

> `readonly` **kind**: `"normalized"`

Defined in: [src/ships/ship-loadout.ts:353](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/ship-loadout.ts#L353)

Discriminator for a successful normalization.

***

### previousQuality

> `readonly` **previousQuality**: `number`

Defined in: [src/ships/ship-loadout.ts:359](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/ship-loadout.ts#L359)

Quality reported by the fitted module before normalization, in `[0, 1]`. A block
that stated no modifiers still reports the quality it stated, so this reads `1` for
a completed roll whose figures this call was the first to spell out.

***

### quality

> `readonly` **quality**: `1`

Defined in: [src/ships/ship-loadout.ts:361](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/ship-loadout.ts#L361)

Completed engineering quality. Always `1`.
