[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / SUITS

# Variable: SUITS

> `const` **SUITS**: readonly [`Suit`](../wiki/equipment.Interface.Suit)[]

Defined in: [src/equipment/suits.ts:129](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/equipment/suits.ts#L129)

Every personal suit, including the non-upgradeable Flight Suit.

## Example

```ts
import { SUITS } from '@elite-dangerous-almanac/core/equipment/suits';
SUITS.find((suit) => suit.family === 'utilitysuit')?.name; // -> 'Maverick Suit'
```
