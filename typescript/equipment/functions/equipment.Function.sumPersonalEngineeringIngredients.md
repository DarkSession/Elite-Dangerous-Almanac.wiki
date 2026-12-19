[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / sumPersonalEngineeringIngredients

# Function: sumPersonalEngineeringIngredients()

> **sumPersonalEngineeringIngredients**(...`recipes`): [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[]

Defined in: [src/equipment/engineering.ts:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/typescript/src/equipment/engineering.ts#L31)

Combine personal-engineering shopping lists by symbol.

## Parameters

### recipes

...readonly (readonly [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[])[]

Ingredient lists to add. Input records are not modified.

## Returns

[`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[]

One mutable result record per symbol, in first-seen order.

## Example

```ts
import { sumPersonalEngineeringIngredients } from '@elite-dangerous-almanac/core/equipment/engineering';
sumPersonalEngineeringIngredients(
  [{ symbol: 'graphene', count: 2 }],
  [{ symbol: 'graphene', count: 5 }],
); // -> [{ symbol: 'graphene', count: 7 }]
```
