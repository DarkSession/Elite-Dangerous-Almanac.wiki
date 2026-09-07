[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getPersonalModification

# Function: getPersonalModification()

> **getPersonalModification**(`symbol`): [`PersonalModification`](../wiki/equipment.Interface.PersonalModification) \| `null`

Defined in: [src/equipment/modifications.ts:98](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/equipment/modifications.ts#L98)

Look up a personal-equipment modification by recipe symbol, case-insensitively.

## Parameters

### symbol

`string`

Recipe symbol such as `"suit_nightvision"` or
`"weapon_range_kinetic"`, matched case-insensitively after trimming surrounding
whitespace.

## Returns

[`PersonalModification`](../wiki/equipment.Interface.PersonalModification) \| `null`

The frozen modification record, or `null` when unknown.

## Throws

If `symbol` is present and not a string. A nullish symbol is a
miss, answered like an unrecognised one.

## Example

```ts
import { getPersonalModification } from '@elite-dangerous-almanac/core/equipment/modifications';
getPersonalModification('suit_nightvision')?.name; // -> 'Night Vision'
```
