[@elite-dangerous-almanac/core](../wiki/modules) / [ships/blueprint-costs](../wiki/ships.blueprint-costs) / BlueprintGradeCosts

# Type Alias: BlueprintGradeCosts

> **BlueprintGradeCosts** = `Readonly`\<`Record`\<`string`, readonly [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[]\>\>

Defined in: [src/ships/blueprint-costs.ts:41](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/typescript/src/ships/blueprint-costs.ts#L41)

Material recipes for one blueprint, keyed by grade (`"1"`–`"5"`). Each list is the
cost of one roll at that grade.

## Example

```ts
import type { BlueprintGradeCosts } from '@elite-dangerous-almanac/core/ships/blueprint-costs';

const costs: BlueprintGradeCosts = {
  '1': [{ symbol: 'Phosphorus', name: 'Phosphorus', count: 1 }],
};
```
