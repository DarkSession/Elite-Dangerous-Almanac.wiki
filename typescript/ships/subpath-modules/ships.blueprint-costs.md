[@elite-dangerous-almanac/core](../wiki/modules) / ships/blueprint-costs

# ships/blueprint-costs

The **blueprint cost catalogue** — material shopping lists kept separate from
blueprint mechanics, so a consumer that only prices a recipe bundles neither the
mechanics nor the whole build facade.

Each blueprint id maps its available grades to what one roll at that grade costs.
Use [getBlueprintGradeCost](../wiki/ships.blueprint-costs.Function.getBlueprintGradeCost) for that per-roll recipe or [getBlueprintCost](../wiki/ships.blueprint-costs.Function.getBlueprintCost)
for the complete weighted climb to a target grade. Both answer with a
[BlueprintCost](../wiki/ships.blueprint-costs.Interface.BlueprintCost) — the materials consumed *and* the **Merc Coin** billed beside
them, since some recipes charge a currency as well. The matching stat modifiers live in
`ships/blueprints`.

Data from EDCD/coriolis-data (`modifications/blueprints.json`), with Operations and
Anti-Guardian recipes from the Inara registry and Frontier update notes; see
[`data/ships/SOURCES.md`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/data/ships/SOURCES.md).

## Interfaces

- [BlueprintCost](../wiki/ships.blueprint-costs.Interface.BlueprintCost)

## Type Aliases

- [BlueprintGradeCosts](../wiki/ships.blueprint-costs.TypeAlias.BlueprintGradeCosts)
- [BlueprintMercCoinCosts](../wiki/ships.blueprint-costs.TypeAlias.BlueprintMercCoinCosts)

## Variables

- [BLUEPRINT\_COSTS](../wiki/ships.blueprint-costs.Variable.BLUEPRINT_COSTS)
- [BLUEPRINT\_MERC\_COIN\_COSTS](../wiki/ships.blueprint-costs.Variable.BLUEPRINT_MERC_COIN_COSTS)

## Functions

- [getBlueprintCost](../wiki/ships.blueprint-costs.Function.getBlueprintCost)
- [getBlueprintCosts](../wiki/ships.blueprint-costs.Function.getBlueprintCosts)
- [getBlueprintGradeCost](../wiki/ships.blueprint-costs.Function.getBlueprintGradeCost)
