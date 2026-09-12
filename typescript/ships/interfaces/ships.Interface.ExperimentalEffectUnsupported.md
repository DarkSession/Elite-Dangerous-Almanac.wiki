[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUnsupported

# Interface: ExperimentalEffectUnsupported

Defined in: [src/ships/ship-loadout.ts:315](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/typescript/src/ships/ship-loadout.ts#L315)

Effect-only edit that cannot be performed losslessly.

## Properties

### code

> `readonly` **code**: [`ExperimentalEffectMutationCode`](../wiki/ships.TypeAlias.ExperimentalEffectMutationCode)

Defined in: [src/ships/ship-loadout.ts:319](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/typescript/src/ships/ship-loadout.ts#L319)

Stable machine-readable reason for the refusal.

***

### kind

> `readonly` **kind**: `"unsupported"`

Defined in: [src/ships/ship-loadout.ts:317](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/typescript/src/ships/ship-loadout.ts#L317)

Discriminator for a refused edit.

***

### params

> `readonly` **params**: [`LoadoutIssueParams`](../wiki/ships.TypeAlias.LoadoutIssueParams)

Defined in: [src/ships/ship-loadout.ts:321](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/typescript/src/ships/ship-loadout.ts#L321)

Language-neutral values describing the fitted article and requested edit.
