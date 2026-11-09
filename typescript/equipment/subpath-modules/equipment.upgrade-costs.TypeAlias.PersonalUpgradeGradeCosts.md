[@elite-dangerous-almanac/core](../wiki/modules) / [equipment/upgrade-costs](../wiki/equipment.upgrade-costs) / PersonalUpgradeGradeCosts

# Type Alias: PersonalUpgradeGradeCosts

> **PersonalUpgradeGradeCosts** = `Readonly`\<`Record`\<`"2"` \| `"3"` \| `"4"` \| `"5"`, readonly [`PersonalEngineeringIngredient`](../wiki/equipment.Interface.PersonalEngineeringIngredient)[]\>\>

Defined in: [src/equipment/upgrade-costs.ts:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/typescript/src/equipment/upgrade-costs.ts#L36)

One equipment recipe family's costs, keyed by the target grade `"2"` through `"5"`.
Each list is the one-time cost of upgrading from the preceding grade.

## Example

```ts
import type { PersonalUpgradeGradeCosts } from '@elite-dangerous-almanac/core/equipment/upgrade-costs';

const costs: PersonalUpgradeGradeCosts = {
  '2': [{ symbol: 'suitschematic', count: 1 }],
  '3': [],
  '4': [],
  '5': [],
};
costs['2'][0]?.count; // -> 1
```
