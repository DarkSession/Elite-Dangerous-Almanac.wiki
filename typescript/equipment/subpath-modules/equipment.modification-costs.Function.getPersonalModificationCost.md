[@elite-dangerous-almanac/core](../wiki/modules) / [equipment/modification-costs](../wiki/equipment.modification-costs) / getPersonalModificationCost

# Function: getPersonalModificationCost()

> **getPersonalModificationCost**(`symbol`): readonly [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[] \| `null`

Defined in: [src/equipment/modification-costs.ts:49](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/equipment/modification-costs.ts#L49)

Look up a personal modification's one-application material cost.

## Parameters

### symbol

`string`

Recipe symbol, such as `"suit_nightvision"` or
`"weapon_range_kinetic"`, matched case-insensitively after trimming surrounding
whitespace.

## Returns

readonly [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[] \| `null`

The frozen ingredient list, or `null` when unknown.

## Throws

If `symbol` is present and not a string. A nullish symbol is a
miss, answered like an unrecognised one.

## Example

```ts
import { getPersonalModificationCost } from '@elite-dangerous-almanac/core/equipment/modification-costs';
getPersonalModificationCost('suit_nightvision')?.[0]?.symbol; // -> 'surveillanceequipment'
```
