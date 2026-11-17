[@elite-dangerous-almanac/core](../wiki/modules) / [equipment/upgrade-costs](../wiki/equipment.upgrade-costs) / getSuitUpgradeStepCost

# Function: getSuitUpgradeStepCost()

> **getSuitUpgradeStepCost**(`family`, `targetGrade`): readonly [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[] \| `null`

Defined in: [src/equipment/upgrade-costs.ts:97](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/be5678fa767926bbae72af32e534fed4664c8dd4/typescript/src/equipment/upgrade-costs.ts#L97)

Get the one-step cost of upgrading a suit to a target grade.

## Parameters

### family

`string`

Grade-independent suit family, e.g. `"utilitysuit"`, matched
case-insensitively after trimming surrounding whitespace.

### targetGrade

`number`

Grade being reached, integer `2`–`5`.

## Returns

readonly [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[] \| `null`

The frozen ingredient list, or `null` for an unknown/non-upgradeable suit.

## Throws

If `family` is present and not a string. A nullish family is a
miss, answered like an unrecognised one.

## Throws

If `targetGrade` is not an integer from 2 through 5.

## Example

```ts
import { getSuitUpgradeStepCost } from '@elite-dangerous-almanac/core/equipment/upgrade-costs';
getSuitUpgradeStepCost('utilitysuit', 2)?.[0]?.symbol; // -> 'suitschematic'
```
