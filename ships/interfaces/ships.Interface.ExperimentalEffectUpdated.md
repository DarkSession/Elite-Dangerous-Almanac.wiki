[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUpdated

# Interface: ExperimentalEffectUpdated

Defined in: [src/ships/ship-loadout.ts:296](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L296)

Successful effect-only engineering edit.

## Properties

### experimentalEffectSymbol

> `readonly` **experimentalEffectSymbol**: `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:302](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L302)

Effect symbol after the edit, or `null` when it was removed.

***

### kind

> `readonly` **kind**: `"updated"`

Defined in: [src/ships/ship-loadout.ts:298](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L298)

Discriminator for an edit that changed the fitted module.

***

### previousExperimentalEffectSymbol

> `readonly` **previousExperimentalEffectSymbol**: `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:300](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L300)

Effect symbol before the edit, or `null` when none was present.
