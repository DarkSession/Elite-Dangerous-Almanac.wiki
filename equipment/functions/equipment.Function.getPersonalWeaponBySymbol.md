[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getPersonalWeaponBySymbol

# Function: getPersonalWeaponBySymbol()

> **getPersonalWeaponBySymbol**(`symbol`): [`PersonalWeapon`](../wiki/equipment.Interface.PersonalWeapon) \| `null`

Defined in: [src/equipment/weapons.ts:116](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/equipment/weapons.ts#L116)

Look up a handheld weapon by its Frontier journal symbol, case-insensitively.

## Parameters

### symbol

`string`

Journal item id such as `"wpn_m_assaultrifle_kinetic_fauto"`,
matched case-insensitively after trimming surrounding whitespace.

## Returns

[`PersonalWeapon`](../wiki/equipment.Interface.PersonalWeapon) \| `null`

The frozen weapon record, or `null` when unknown.

## Throws

If `symbol` is present and not a string. A nullish symbol is a
miss, answered like an unrecognised one.

## Example

```ts
import { getPersonalWeaponBySymbol } from '@elite-dangerous-almanac/core/equipment/weapons';
getPersonalWeaponBySymbol('wpn_m_assaultrifle_kinetic_fauto')?.name; // -> 'Karma AR-50'
```
