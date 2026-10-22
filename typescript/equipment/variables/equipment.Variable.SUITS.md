[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / SUITS

# Variable: SUITS

> `const` **SUITS**: readonly [`Suit`](../wiki/equipment.Interface.Suit)[]

Defined in: [src/equipment/suits.ts:165](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/typescript/src/equipment/suits.ts#L165)

Every personal suit, including the non-upgradeable Flight Suit.

## Example

```ts
import { SUITS } from '@elite-dangerous-almanac/core/equipment/suits';
SUITS.find((suit) => suit.family === 'utilitysuit')?.name; // -> 'Maverick Suit'
```
