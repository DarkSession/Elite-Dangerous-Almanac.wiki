[@elite-dangerous-almanac/core](../wiki/modules) / [ships/blueprint-costs](../wiki/ships.blueprint-costs) / BlueprintGradeCosts

# Type Alias: BlueprintGradeCosts

> **BlueprintGradeCosts** = `Readonly`\<`Record`\<`string`, readonly [`EngineeringMaterial`](../wiki/ships.Interface.EngineeringMaterial)[]\>\>

Defined in: [src/ships/blueprint-costs.ts:41](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/43af850aef52f9e841fa8259e6d7cc3d65df2211/typescript/src/ships/blueprint-costs.ts#L41)

Material recipes for one blueprint, keyed by grade (`"1"`–`"5"`). Each list is the
cost of one roll at that grade.

## Example

```ts
import type { BlueprintGradeCosts } from '@elite-dangerous-almanac/core/ships/blueprint-costs';

const costs: BlueprintGradeCosts = {
  '1': [{ symbol: 'Phosphorus', name: 'Phosphorus', count: 1 }],
};
```
