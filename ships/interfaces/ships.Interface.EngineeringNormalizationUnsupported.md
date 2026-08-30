[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringNormalizationUnsupported

# Interface: EngineeringNormalizationUnsupported

Defined in: [src/ships/ship-loadout.ts:365](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/ship-loadout.ts#L365)

Engineering state that cannot be normalized losslessly.

## Properties

### code

> `readonly` **code**: [`EngineeringNormalizationCode`](../wiki/ships.TypeAlias.EngineeringNormalizationCode)

Defined in: [src/ships/ship-loadout.ts:369](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/ship-loadout.ts#L369)

Stable machine-readable reason for the refusal.

***

### kind

> `readonly` **kind**: `"unsupported"`

Defined in: [src/ships/ship-loadout.ts:367](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/ship-loadout.ts#L367)

Discriminator for a refused normalization.

***

### params

> `readonly` **params**: [`LoadoutIssueParams`](../wiki/ships.TypeAlias.LoadoutIssueParams)

Defined in: [src/ships/ship-loadout.ts:371](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f5c38728404d47f9ee9d0b99fb6c4ff29af0cb8/typescript/src/ships/ship-loadout.ts#L371)

Language-neutral values describing the fitted engineering identity.
