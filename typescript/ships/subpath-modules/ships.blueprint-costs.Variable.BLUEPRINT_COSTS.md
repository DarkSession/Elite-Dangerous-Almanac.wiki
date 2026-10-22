[@elite-dangerous-almanac/core](../wiki/modules) / [ships/blueprint-costs](../wiki/ships.blueprint-costs) / BLUEPRINT\_COSTS

# Variable: BLUEPRINT\_COSTS

> `const` **BLUEPRINT\_COSTS**: `Readonly`\<`Record`\<`string`, [`BlueprintGradeCosts`](../wiki/ships.blueprint-costs.TypeAlias.BlueprintGradeCosts)\>\>

Defined in: [src/ships/blueprint-costs.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/ships/blueprint-costs.ts#L60)

Every craftable blueprint's per-roll material recipes, keyed by Frontier symbol and then grade.

## Remarks

Its ids and grade sets are the craftable subset of `BLUEPRINTS` from
`ships/blueprints`. Fixed reward identities with mechanics but no ordinary craft
route are deliberately absent. The catalogues are separate runtime payloads so a
mechanics-only consumer pays for neither material names nor counts.

## Example

```ts
import { BLUEPRINT_COSTS } from '@elite-dangerous-almanac/core/ships/blueprint-costs';

BLUEPRINT_COSTS['FSD_LongRange']?.['5'];
// -> [{ symbol: 'Arsenic', name: 'Arsenic', count: 1 }, ...]
```
