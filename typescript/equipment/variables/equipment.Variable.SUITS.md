[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / SUITS

# Variable: SUITS

> `const` **SUITS**: readonly [`Suit`](../wiki/equipment.Interface.Suit)[]

Defined in: [src/equipment/suits.ts:165](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/df6b859ab0a6b7313f56ca75d4f7381867797a5f/typescript/src/equipment/suits.ts#L165)

Every personal suit, including the non-upgradeable Flight Suit.

## Example

```ts
import { SUITS } from '@elite-dangerous-almanac/core/equipment/suits';
SUITS.find((suit) => suit.family === 'utilitysuit')?.name; // -> 'Maverick Suit'
```
