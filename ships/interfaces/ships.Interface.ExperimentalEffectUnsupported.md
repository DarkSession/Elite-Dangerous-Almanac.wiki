[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUnsupported

# Interface: ExperimentalEffectUnsupported

Defined in: [src/ships/ship-loadout.ts:314](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L314)

Effect-only edit that cannot be performed losslessly.

## Properties

### code

> `readonly` **code**: [`ExperimentalEffectMutationCode`](../wiki/ships.TypeAlias.ExperimentalEffectMutationCode)

Defined in: [src/ships/ship-loadout.ts:318](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L318)

Stable machine-readable reason for the refusal.

***

### kind

> `readonly` **kind**: `"unsupported"`

Defined in: [src/ships/ship-loadout.ts:316](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L316)

Discriminator for a refused edit.

***

### params

> `readonly` **params**: [`LoadoutIssueParams`](../wiki/ships.TypeAlias.LoadoutIssueParams)

Defined in: [src/ships/ship-loadout.ts:320](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/ship-loadout.ts#L320)

Language-neutral values describing the fitted article and requested edit.
