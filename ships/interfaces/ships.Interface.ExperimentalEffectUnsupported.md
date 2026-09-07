[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUnsupported

# Interface: ExperimentalEffectUnsupported

Defined in: [src/ships/ship-loadout.ts:315](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/ship-loadout.ts#L315)

Effect-only edit that cannot be performed losslessly.

## Properties

### code

> `readonly` **code**: [`ExperimentalEffectMutationCode`](../wiki/ships.TypeAlias.ExperimentalEffectMutationCode)

Defined in: [src/ships/ship-loadout.ts:319](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/ship-loadout.ts#L319)

Stable machine-readable reason for the refusal.

***

### kind

> `readonly` **kind**: `"unsupported"`

Defined in: [src/ships/ship-loadout.ts:317](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/ship-loadout.ts#L317)

Discriminator for a refused edit.

***

### params

> `readonly` **params**: [`LoadoutIssueParams`](../wiki/ships.TypeAlias.LoadoutIssueParams)

Defined in: [src/ships/ship-loadout.ts:321](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/ships/ship-loadout.ts#L321)

Language-neutral values describing the fitted article and requested edit.
