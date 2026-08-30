[@elite-dangerous-almanac/core](../wiki/modules) / [ships/blueprint-costs](../wiki/ships.blueprint-costs) / BlueprintMercCoinCosts

# Type Alias: BlueprintMercCoinCosts

> **BlueprintMercCoinCosts** = `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/ships/blueprint-costs.ts:262](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/21222ea892c9e67017c1506c60a4f01e53bec7d2/typescript/src/ships/blueprint-costs.ts#L262)

Merc Coin charged for **one roll** of a blueprint, keyed by grade (`"1"`–`"5"`).

## Example

```ts
import type { BlueprintMercCoinCosts } from '@elite-dangerous-almanac/core/ships/blueprint-costs';

const costs: BlueprintMercCoinCosts = { '2': 5, '3': 10 };
```
