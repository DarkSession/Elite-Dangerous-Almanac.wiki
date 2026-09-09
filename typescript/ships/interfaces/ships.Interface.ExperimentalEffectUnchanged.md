[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUnchanged

# Interface: ExperimentalEffectUnchanged

Defined in: [src/ships/ship-loadout.ts:307](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/typescript/src/ships/ship-loadout.ts#L307)

Effect-only edit that requested the fitted module's current effect.

## Properties

### experimentalEffectSymbol

> `readonly` **experimentalEffectSymbol**: `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:311](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/typescript/src/ships/ship-loadout.ts#L311)

Current effect symbol, or `null` when none is present.

***

### kind

> `readonly` **kind**: `"unchanged"`

Defined in: [src/ships/ship-loadout.ts:309](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/typescript/src/ships/ship-loadout.ts#L309)

Discriminator for a no-op edit.
