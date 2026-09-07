[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringNormalized

# Interface: EngineeringNormalized

Defined in: [src/ships/ship-loadout.ts:353](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/ship-loadout.ts#L353)

Engineering state recomputed at completed quality.

## Properties

### kind

> `readonly` **kind**: `"normalized"`

Defined in: [src/ships/ship-loadout.ts:355](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/ship-loadout.ts#L355)

Discriminator for a successful normalization.

***

### previousQuality

> `readonly` **previousQuality**: `number`

Defined in: [src/ships/ship-loadout.ts:361](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/ship-loadout.ts#L361)

Quality reported by the fitted module before normalization, in `[0, 1]`. A block
that stated no modifiers still reports the quality it stated, so this reads `1` for
a completed roll whose figures this call was the first to spell out.

***

### quality

> `readonly` **quality**: `1`

Defined in: [src/ships/ship-loadout.ts:363](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/ship-loadout.ts#L363)

Completed engineering quality. Always `1`.
