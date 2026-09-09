[@elite-dangerous-almanac/core](../wiki/modules) / [ships/blueprint-costs](../wiki/ships.blueprint-costs) / BlueprintMercCoinCosts

# Type Alias: BlueprintMercCoinCosts

> **BlueprintMercCoinCosts** = `Readonly`\<`Record`\<`string`, `number`\>\>

Defined in: [src/ships/blueprint-costs.ts:262](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/5f8688953701cab881780a8e9b82a34e98ec98fd/typescript/src/ships/blueprint-costs.ts#L262)

Merc Coin charged for **one roll** of a blueprint, keyed by grade (`"1"`–`"5"`).

## Example

```ts
import type { BlueprintMercCoinCosts } from '@elite-dangerous-almanac/core/ships/blueprint-costs';

const costs: BlueprintMercCoinCosts = { '2': 5, '3': 10 };
```
