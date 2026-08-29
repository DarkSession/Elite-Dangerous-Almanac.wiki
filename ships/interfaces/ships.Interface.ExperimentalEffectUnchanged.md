[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUnchanged

# Interface: ExperimentalEffectUnchanged

Defined in: [src/ships/ship-loadout.ts:305](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/ship-loadout.ts#L305)

Effect-only edit that requested the fitted module's current effect.

## Properties

### experimentalEffectSymbol

> `readonly` **experimentalEffectSymbol**: `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:309](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/ship-loadout.ts#L309)

Current effect symbol, or `null` when none is present.

***

### kind

> `readonly` **kind**: `"unchanged"`

Defined in: [src/ships/ship-loadout.ts:307](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/39cd92ffb8c1f89a4dc04a43c523093f0cd4af98/typescript/src/ships/ship-loadout.ts#L307)

Discriminator for a no-op edit.
