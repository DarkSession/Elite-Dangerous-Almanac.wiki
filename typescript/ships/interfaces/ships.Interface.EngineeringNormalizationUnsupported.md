[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringNormalizationUnsupported

# Interface: EngineeringNormalizationUnsupported

Defined in: [src/ships/ship-loadout.ts:367](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L367)

Engineering state that cannot be normalized losslessly.

## Properties

### code

> `readonly` **code**: [`EngineeringNormalizationCode`](../wiki/ships.TypeAlias.EngineeringNormalizationCode)

Defined in: [src/ships/ship-loadout.ts:371](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L371)

Stable machine-readable reason for the refusal.

***

### kind

> `readonly` **kind**: `"unsupported"`

Defined in: [src/ships/ship-loadout.ts:369](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L369)

Discriminator for a refused normalization.

***

### params

> `readonly` **params**: [`LoadoutIssueParams`](../wiki/ships.TypeAlias.LoadoutIssueParams)

Defined in: [src/ships/ship-loadout.ts:373](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/typescript/src/ships/ship-loadout.ts#L373)

Language-neutral values describing the fitted engineering identity.
