[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / sumPersonalEngineeringIngredients

# Function: sumPersonalEngineeringIngredients()

> **sumPersonalEngineeringIngredients**(...`recipes`): [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[]

Defined in: [src/equipment/engineering.ts:31](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/2eb584a5d7277eefab1452d550314f5721db5f55/typescript/src/equipment/engineering.ts#L31)

Combine personal-engineering shopping lists by symbol.

## Parameters

### recipes

...readonly readonly [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[][]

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
