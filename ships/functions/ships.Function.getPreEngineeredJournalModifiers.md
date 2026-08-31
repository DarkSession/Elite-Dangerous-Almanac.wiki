[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getPreEngineeredJournalModifiers

# Function: getPreEngineeredJournalModifiers()

> **getPreEngineeredJournalModifiers**(`variant`): [`EngineeringModifier`](../wiki/ships.Interface.EngineeringModifier)[]

Defined in: [src/ships/pre-engineered-stats.ts:157](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6bfb9f530ceaf5a8e4c518c34e5a2057e781260f/typescript/src/ships/pre-engineered-stats.ts#L157)

The journal-shaped fixed modifiers a pre-engineered variant reports when fitted.

Primitive recipe labels are translated to the labels a `Loadout` event uses for the
variant's exact base module. A baked damage conversion is expanded into the journal's
per-damage-type modifiers. Festive variants therefore resolve through the same path as
every other fixed article.

## Parameters

### variant

[`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant)

A pre-engineered variant.

## Returns

[`EngineeringModifier`](../wiki/ships.Interface.EngineeringModifier)[]

Its computable fixed modifiers in journal representation, or an empty array
when its symbol is unknown or it moves no stat the catalogue carries. A `mercenary` row
publishes no stat block, so what its baked experimental effect moves is the whole of
what it reports — the same block `ShipLoadout.setPreEngineeredVariant` fits.

## Example

```ts
import { getPreEngineeredVariants } from '@elite-dangerous-almanac/core/ships/pre-engineered';
import { getPreEngineeredJournalModifiers } from '@elite-dangerous-almanac/core/ships/pre-engineered-stats';

const red = getPreEngineeredVariants('Hpt_FlakMortar_Turret_Medium')
    .find((variant) => variant.blueprintSymbol === 'Decorative_Red')!;
getPreEngineeredJournalModifiers(red);
// -> [{ Label: 'DamagePerSecond', Value: 0.17, OriginalValue: 17 }, { Label: 'Damage', Value: 0.34, OriginalValue: 34 }]
```
