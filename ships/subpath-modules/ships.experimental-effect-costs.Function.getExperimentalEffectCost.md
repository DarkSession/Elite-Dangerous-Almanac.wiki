[@elite-dangerous-almanac/core](../wiki/modules) / [ships/experimental-effect-costs](../wiki/ships.experimental-effect-costs) / getExperimentalEffectCost

# Function: getExperimentalEffectCost()

> **getExperimentalEffectCost**(`experimentalEffectSymbol`): readonly [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[] \| `null`

Defined in: [src/ships/experimental-effect-costs.ts:60](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/ed4ad9cf47e49e1393ceb934579e04c2e43fa702/typescript/src/ships/experimental-effect-costs.ts#L60)

Look up an experimental effect's one-application material cost.

## Parameters

### experimentalEffectSymbol

`string`

The effect id, e.g. `"special_fsd_heavy"`, matched
case-insensitively after trimming surrounding whitespace.

## Returns

readonly [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[] \| `null`

The frozen material list, or `null` if the effect is unknown.

## Remarks

Materials are the whole cost: an experimental effect charges no Merc Coin, unlike the
25 blueprints whose [getBlueprintCost](../wiki/ships.blueprint-costs.Function.getBlueprintCost)
reports a non-zero `mercCoins`.

## Throws

If `experimentalEffectSymbol` is present and not a string. A nullish
`experimentalEffectSymbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getExperimentalEffectCost } from '@elite-dangerous-almanac/core/ships/experimental-effect-costs';

getExperimentalEffectCost('special_fsd_heavy');
// -> [{ symbol: 'DisruptedWakeEchoes', ... }, ...]
```
