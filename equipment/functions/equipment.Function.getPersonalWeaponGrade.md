[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getPersonalWeaponGrade

# Function: getPersonalWeaponGrade()

> **getPersonalWeaponGrade**(`weapon`, `grade`): [`PersonalWeaponGrade`](../wiki/equipment.Interface.PersonalWeaponGrade) \| `null`

Defined in: [src/equipment/weapons.ts:154](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/equipment/weapons.ts#L154)

Read one handheld weapon's stats at a grade.

## Parameters

### weapon

[`PersonalWeapon`](../wiki/equipment.Interface.PersonalWeapon)

A catalogue weapon record.

### grade

`number`

Integer grade `1`–`5`.

## Returns

[`PersonalWeaponGrade`](../wiki/equipment.Interface.PersonalWeaponGrade) \| `null`

The frozen grade record, or `null` when the record carries no such grade.
Every catalogued weapon carries all five, so the `null` is the same promise
[getSuitGrade](../wiki/equipment.Function.getSuitGrade) makes rather than an outcome the shipped catalogue produces —
write the two the same way and neither can surprise you.

## Throws

If `grade` is not an integer from 1 through 5.

## Example

```ts
import { PERSONAL_WEAPONS, getPersonalWeaponGrade } from '@elite-dangerous-almanac/core/equipment/weapons';
getPersonalWeaponGrade(PERSONAL_WEAPONS[0]!, 5)?.modificationSlots; // -> 4
```
