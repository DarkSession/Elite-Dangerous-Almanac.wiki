[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PERSONAL\_MODIFICATIONS

# Variable: PERSONAL\_MODIFICATIONS

> `const` **PERSONAL\_MODIFICATIONS**: `Readonly`\<`Record`\<`string`, [`PersonalModification`](../wiki/equipment.Interface.PersonalModification)\>\>

Defined in: [src/equipment/modifications.ts:70](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1c02123e56d2a07309757893336a1c243e6a4a19/typescript/src/equipment/modifications.ts#L70)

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
