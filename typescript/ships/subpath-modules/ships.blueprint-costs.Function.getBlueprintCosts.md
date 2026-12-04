[@elite-dangerous-almanac/core](../wiki/modules) / [ships/blueprint-costs](../wiki/ships.blueprint-costs) / getBlueprintCosts

# Function: getBlueprintCosts()

> **getBlueprintCosts**(`blueprintSymbol`): `Readonly`\<`Record`\<`string`, readonly [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[]\>\> \| `null`

Defined in: [src/ships/blueprint-costs.ts:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/blueprint-costs.ts#L86)

Look up all per-grade material recipes for one blueprint.

## Parameters

### blueprintSymbol

`string`

The blueprint id, e.g. `"FSD_LongRange"`, matched
case-insensitively after trimming surrounding whitespace.

## Returns

`Readonly`\<`Record`\<`string`, readonly [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[]\>\> \| `null`

The frozen grade-to-material-list record, or `null` if no ordinary craft
cost is catalogued (including a known fixed reward identity).

## Remarks

The material half only, straight from the catalogue. The Merc Coin some recipes charge
beside it lives in [BLUEPRINT\_MERC\_COIN\_COSTS](../wiki/ships.blueprint-costs.Variable.BLUEPRINT_MERC_COIN_COSTS); use [getBlueprintGradeCost](../wiki/ships.blueprint-costs.Function.getBlueprintGradeCost)
or [getBlueprintCost](../wiki/ships.blueprint-costs.Function.getBlueprintCost) to get both halves of a cost together.

## Throws

If `blueprintSymbol` is present and not a string. A nullish
`blueprintSymbol` is a miss, answered the way an unrecognised one is.

## Example

```ts
import { getBlueprintCosts } from '@elite-dangerous-almanac/core/ships/blueprint-costs';

getBlueprintCosts('FSD_LongRange')?.['5'];
// -> [{ symbol: 'Arsenic', name: 'Arsenic', count: 1 }, ...]
```
