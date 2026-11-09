[@elite-dangerous-almanac/core](../wiki/modules) / [equipment/modification-costs](../wiki/equipment.modification-costs) / PERSONAL\_MODIFICATION\_COSTS

# Variable: PERSONAL\_MODIFICATION\_COSTS

> `const` **PERSONAL\_MODIFICATION\_COSTS**: `Readonly`\<`Record`\<`string`, readonly [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[]\>\>

Defined in: [src/equipment/modification-costs.ts:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/equipment/modification-costs.ts#L30)

Every personal-modification recipe's one-application material list.

## Remarks

Its keys exactly match `PERSONAL_MODIFICATIONS` from `equipment/modifications`. The
catalogues are separate runtime payloads so identity-only consumers do not bundle
ingredient symbols and counts.

## Example

```ts
import { PERSONAL_MODIFICATION_COSTS } from '@elite-dangerous-almanac/core/equipment/modification-costs';
PERSONAL_MODIFICATION_COSTS['suit_nightvision']?.[0]?.symbol; // -> 'surveillanceequipment'
```
