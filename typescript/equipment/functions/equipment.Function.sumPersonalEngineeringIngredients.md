[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / sumPersonalEngineeringIngredients

# Function: sumPersonalEngineeringIngredients()

> **sumPersonalEngineeringIngredients**(...`recipes`): [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[]

Defined in: [src/equipment/engineering.ts:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/typescript/src/equipment/engineering.ts#L31)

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
