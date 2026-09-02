[@elite-dangerous-almanac/core](../wiki/modules) / [ships/blueprint-costs](../wiki/ships.blueprint-costs) / BlueprintMercCoinCosts

# Type Alias: BlueprintMercCoinCosts

> **BlueprintMercCoinCosts** = `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/ships/blueprint-costs.ts:262](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/blueprint-costs.ts#L262)

Merc Coin charged for **one roll** of a blueprint, keyed by grade (`"1"`–`"5"`).

## Example

```ts
import type { BlueprintMercCoinCosts } from '@elite-dangerous-almanac/core/ships/blueprint-costs';

const costs: BlueprintMercCoinCosts = { '2': 5, '3': 10 };
```
