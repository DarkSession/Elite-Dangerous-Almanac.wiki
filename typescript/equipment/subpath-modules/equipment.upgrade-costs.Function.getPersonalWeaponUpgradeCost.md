[@elite-dangerous-almanac/core](../wiki/modules) / [equipment/upgrade-costs](../wiki/equipment.upgrade-costs) / getPersonalWeaponUpgradeCost

# Function: getPersonalWeaponUpgradeCost()

> **getPersonalWeaponUpgradeCost**(`symbol`, `targetGrade`, `currentGrade?`): [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[] \| `null`

Defined in: [src/equipment/upgrade-costs.ts:183](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/equipment/upgrade-costs.ts#L183)

Total the weapon upgrade steps above `currentGrade` through `targetGrade`.

## Parameters

### symbol

`string`

Frontier handheld-weapon journal symbol, matched
case-insensitively after trimming surrounding whitespace.

### targetGrade

`number`

Desired grade, integer `1`–`5`.

### currentGrade?

`number` = `1`

Current grade, integer `1`–`5`; defaults to `1`.

## Returns

[`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[] \| `null`

A summed shopping list, `[]` when no climb remains, or `null` for an unknown
weapon.

## Throws

If `symbol` is present and not a string. A nullish symbol is a
miss, answered like an unrecognised one.

## Throws

If either grade is not an integer from 1 through 5.

## Example

```ts
import { getPersonalWeaponUpgradeCost } from '@elite-dangerous-almanac/core/equipment/upgrade-costs';
const symbol = 'wpn_m_assaultrifle_kinetic_fauto';
getPersonalWeaponUpgradeCost(symbol, 5, 4)?.find(({ symbol }) => symbol === 'weaponcomponent')?.count; // -> 12
```
