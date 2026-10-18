[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / SUITS

# Variable: SUITS

> `const` **SUITS**: readonly [`Suit`](../wiki/equipment.Interface.Suit)[]

Defined in: [src/equipment/suits.ts:165](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/equipment/suits.ts#L165)

Every personal suit, including the non-upgradeable Flight Suit.

## Example

```ts
import { SUITS } from '@elite-dangerous-almanac/core/equipment/suits';
SUITS.find((suit) => suit.family === 'utilitysuit')?.name; // -> 'Maverick Suit'
```
