[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / getPreEngineeredModifiers

# Function: getPreEngineeredModifiers()

> **getPreEngineeredModifiers**(`variant`): [`EngineeringModifier`](../wiki/ships.Interface.EngineeringModifier)[]

Defined in: [src/ships/pre-engineered-stats.ts:99](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/b109b30aecbc40b708eafa608d2606e565c6f6ef/typescript/src/ships/pre-engineered-stats.ts#L99)

The primitive fixed modifiers a pre-engineered variant applies to its base module.

Includes the variant's baked experimental effect. Only labels the module catalogues
carry a base value for can be computed; unsupported hand-set labels are listed by
[unresolvedModifiers](../wiki/ships.Function.unresolvedModifiers). Labels remain in their recipe form, so burst-pattern
internals such as `BurstInterval` are not converted into a journal's derived
`RateOfFire` and `DamagePerSecond`; use [getPreEngineeredStats](../wiki/ships.Function.getPreEngineeredStats) when the resolved
module stats are required.

## Parameters

### variant

[`PreEngineeredVariant`](../wiki/ships.Interface.PreEngineeredVariant)

A pre-engineered variant.

## Returns

[`EngineeringModifier`](../wiki/ships.Interface.EngineeringModifier)[]

One modifier per computable label, or an empty array when the variant carries
neither a stat block nor a baked effect that moves a stat (a `mercenary` row carries no
stat block, so only its baked effect contributes) or its symbol is unknown.

## Example

```ts
import { getPreEngineeredVariants } from '@elite-dangerous-almanac/core/ships/pre-engineered';
import { getPreEngineeredModifiers } from '@elite-dangerous-almanac/core/ships/pre-engineered-stats';

const railgun = getPreEngineeredVariants('Hpt_Railgun_Fixed_Medium')
    .find((variant) => variant.blueprintSymbol === 'Weapon_HighCapacity');
if (railgun) getPreEngineeredModifiers(railgun);
// -> [{ Label: 'Mass', Value: 2.85, OriginalValue: 1.5 }, ...]
```
