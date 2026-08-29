[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PERSONAL\_MODIFICATIONS

# Variable: PERSONAL\_MODIFICATIONS

> `const` **PERSONAL\_MODIFICATIONS**: `Readonly`\<`Record`\<`string`, [`PersonalModification`](../wiki/equipment.Interface.PersonalModification)\>\>

Defined in: [src/equipment/modifications.ts:49](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/abc72da740b97eabc33e5ef89b14780a642729df/typescript/src/equipment/modifications.ts#L49)

All 31 suit and weapon engineering recipes, keyed by recipe symbol.

## Remarks

There are 25 distinct display names. Greater Range, Headshot Damage and Higher
Accuracy each have separate Kinetic, Laser and Plasma recipes because their material
costs differ. Their keys end in `_kinetic`, `_laser` or `_plasma`; the journal omits
that suffix, so resolve its value with `resolvePersonalModificationForWeapon` from
`equipment/modification-journal`.

## Example

```ts
import { PERSONAL_MODIFICATIONS } from '@elite-dangerous-almanac/core/equipment/modifications';
PERSONAL_MODIFICATIONS['suit_nightvision']?.name; // -> 'Night Vision'
```
