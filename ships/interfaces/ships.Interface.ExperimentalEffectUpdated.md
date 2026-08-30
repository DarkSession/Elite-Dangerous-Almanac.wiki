[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUpdated

# Interface: ExperimentalEffectUpdated

Defined in: [src/ships/ship-loadout.ts:295](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/ship-loadout.ts#L295)

Successful effect-only engineering edit.

## Properties

### experimentalEffectSymbol

> `readonly` **experimentalEffectSymbol**: `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:301](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/ship-loadout.ts#L301)

Effect symbol after the edit, or `null` when it was removed.

***

### kind

> `readonly` **kind**: `"updated"`

Defined in: [src/ships/ship-loadout.ts:297](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/ship-loadout.ts#L297)

Discriminator for an edit that changed the fitted module.

***

### previousExperimentalEffectSymbol

> `readonly` **previousExperimentalEffectSymbol**: `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:299](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/ship-loadout.ts#L299)

Effect symbol before the edit, or `null` when none was present.
