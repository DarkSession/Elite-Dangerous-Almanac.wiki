[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringNormalized

# Interface: EngineeringNormalized

Defined in: [src/ships/ship-loadout.ts:353](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/ship-loadout.ts#L353)

Engineering state recomputed at completed quality.

## Properties

### kind

> `readonly` **kind**: `"normalized"`

Defined in: [src/ships/ship-loadout.ts:355](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/ship-loadout.ts#L355)

Discriminator for a successful normalization.

***

### previousQuality

> `readonly` **previousQuality**: `number`

Defined in: [src/ships/ship-loadout.ts:361](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/ship-loadout.ts#L361)

Quality reported by the fitted module before normalization, in `[0, 1]`. A block
that stated no modifiers still reports the quality it stated, so this reads `1` for
a completed roll whose figures this call was the first to spell out.

***

### quality

> `readonly` **quality**: `1`

Defined in: [src/ships/ship-loadout.ts:363](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/ship-loadout.ts#L363)

Completed engineering quality. Always `1`.
