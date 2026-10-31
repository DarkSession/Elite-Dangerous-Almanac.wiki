[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getPersonalWeaponByName

# Function: getPersonalWeaponByName()

> **getPersonalWeaponByName**(`name`): [`PersonalWeapon`](../wiki/equipment.Interface.PersonalWeapon) \| `null`

Defined in: [src/equipment/weapons.ts:167](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/equipment/weapons.ts#L167)

Look up a handheld weapon by display name, case-insensitively.

## Parameters

### name

`string`

English display name such as `"Karma AR-50"`; surrounding
whitespace is ignored.

## Returns

[`PersonalWeapon`](../wiki/equipment.Interface.PersonalWeapon) \| `null`

The frozen weapon record, or `null` when unknown.

## Throws

If `name` is present and not a string. A nullish name is a miss,
answered like an unrecognised one.

## Example

```ts
import { getPersonalWeaponByName } from '@elite-dangerous-almanac/core/equipment/weapons';
getPersonalWeaponByName('Karma AR-50')?.symbol; // -> 'wpn_m_assaultrifle_kinetic_fauto'
```
