[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ExperimentalEffectUnchanged

# Interface: ExperimentalEffectUnchanged

Defined in: [src/ships/ship-loadout.ts:305](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/ship-loadout.ts#L305)

Effect-only edit that requested the fitted module's current effect.

## Properties

### experimentalEffectSymbol

> `readonly` **experimentalEffectSymbol**: `string` \| `null`

Defined in: [src/ships/ship-loadout.ts:309](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/ship-loadout.ts#L309)

Current effect symbol, or `null` when none is present.

***

### kind

> `readonly` **kind**: `"unchanged"`

Defined in: [src/ships/ship-loadout.ts:307](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/ship-loadout.ts#L307)

Discriminator for a no-op edit.
