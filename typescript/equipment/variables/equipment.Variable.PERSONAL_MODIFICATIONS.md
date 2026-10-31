[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PERSONAL\_MODIFICATIONS

# Variable: PERSONAL\_MODIFICATIONS

> `const` **PERSONAL\_MODIFICATIONS**: `Readonly`\<`Record`\<`string`, [`PersonalModification`](../wiki/equipment.Interface.PersonalModification)\>\>

Defined in: [src/equipment/modifications.ts:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5ee125fe267a7f4604bb4f21d58809d776a4ebcb/typescript/src/equipment/modifications.ts#L79)

Every suit and weapon engineering recipe, keyed by recipe symbol.

## Remarks

A recipe symbol is finer-grained than a display name: Greater Range, Headshot Damage
and Improved Hip Fire Accuracy each have separate Kinetic, Laser and Plasma recipes
because their material costs differ. Their keys end in `_kinetic`, `_laser` or
`_plasma`; the journal omits that suffix, so resolve its value with
`resolvePersonalModificationForWeapon` from `equipment/modification-journal`.

## Example

```ts
import { PERSONAL_MODIFICATIONS } from '@elite-dangerous-almanac/core/equipment/modifications';
PERSONAL_MODIFICATIONS['suit_increasedo2capacity']?.modifiers[0]?.multiplier; // -> 5
```
