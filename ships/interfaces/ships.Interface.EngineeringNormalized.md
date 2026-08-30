[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringNormalized

# Interface: EngineeringNormalized

Defined in: [src/ships/ship-loadout.ts:352](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L352)

Engineering state recomputed at completed quality.

## Properties

### kind

> `readonly` **kind**: `"normalized"`

Defined in: [src/ships/ship-loadout.ts:354](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L354)

Discriminator for a successful normalization.

***

### previousQuality

> `readonly` **previousQuality**: `number`

Defined in: [src/ships/ship-loadout.ts:360](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L360)

Quality reported by the fitted module before normalization, in `[0, 1]`. A block
that stated no modifiers still reports the quality it stated, so this reads `1` for
a completed roll whose figures this call was the first to spell out.

***

### quality

> `readonly` **quality**: `1`

Defined in: [src/ships/ship-loadout.ts:362](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L362)

Completed engineering quality. Always `1`.
