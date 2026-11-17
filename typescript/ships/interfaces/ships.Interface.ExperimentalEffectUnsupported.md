[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUnsupported

# Interface: ExperimentalEffectUnsupported

Defined in: [src/ships/ship-loadout.ts:315](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/ship-loadout.ts#L315)

Effect-only edit that cannot be performed losslessly.

## Properties

### code

> `readonly` **code**: [`ExperimentalEffectMutationCode`](../wiki/ships.TypeAlias.ExperimentalEffectMutationCode)

Defined in: [src/ships/ship-loadout.ts:319](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/ship-loadout.ts#L319)

Stable machine-readable reason for the refusal.

***

### kind

> `readonly` **kind**: `"unsupported"`

Defined in: [src/ships/ship-loadout.ts:317](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/ship-loadout.ts#L317)

Discriminator for a refused edit.

***

### params

> `readonly` **params**: [`LoadoutIssueParams`](../wiki/ships.TypeAlias.LoadoutIssueParams)

Defined in: [src/ships/ship-loadout.ts:321](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/ships/ship-loadout.ts#L321)

Language-neutral values describing the fitted article and requested edit.
