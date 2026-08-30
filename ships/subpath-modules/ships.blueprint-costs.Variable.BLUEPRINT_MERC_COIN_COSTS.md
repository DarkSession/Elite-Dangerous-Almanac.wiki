[@elite-dangerous-almanac/core](../wiki/modules) / [ships/blueprint-costs](../wiki/ships.blueprint-costs) / BLUEPRINT\_MERC\_COIN\_COSTS

# Variable: BLUEPRINT\_MERC\_COIN\_COSTS

> `const` **BLUEPRINT\_MERC\_COIN\_COSTS**: `Readonly`\<`Record`\<`string`, [`BlueprintMercCoinCosts`](../wiki/ships.blueprint-costs.TypeAlias.BlueprintMercCoinCosts)\>\>

Defined in: [src/ships/blueprint-costs.ts:287](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/ships/blueprint-costs.ts#L287)

The Merc Coin charged per roll by every blueprint that charges any, keyed by Frontier
symbol and then grade.

## Remarks

The raw catalogue behind [BlueprintCost.mercCoins](../wiki/ships.blueprint-costs.Interface.BlueprintCost#merccoins); reach for
[getBlueprintCost](../wiki/ships.blueprint-costs.Function.getBlueprintCost) or [getBlueprintGradeCost](../wiki/ships.blueprint-costs.Function.getBlueprintGradeCost) unless you want the table
itself. A small subset of [BLUEPRINT\_COSTS](../wiki/ships.blueprint-costs.Variable.BLUEPRINT_COSTS) — 25 of its ids, in two shapes.
Twenty-one are the bespoke grade-2–5 recipes that only a Mercenary article, bought
already at grade 1, can be taken through. The other four are ordinary
engineering-menu recipes spanning grades 1–5 that happen to bill the currency too:
`FuelScoop_Efficiency` and the three `*Laser_ThermalPlasmaConversion`. Every other
blueprint is absent rather than zero. Merc Coin has no credit equivalent, so it is
never folded into a material list.

## Example

```ts
import { BLUEPRINT_MERC_COIN_COSTS } from '@elite-dangerous-almanac/core/ships/blueprint-costs';

BLUEPRINT_MERC_COIN_COSTS['CargoRackS5C1_Extended']; // -> { '2': 5, '3': 10, '4': 15, '5': 30 }
Object.hasOwn(BLUEPRINT_MERC_COIN_COSTS, 'FSD_LongRange'); // -> false
```
