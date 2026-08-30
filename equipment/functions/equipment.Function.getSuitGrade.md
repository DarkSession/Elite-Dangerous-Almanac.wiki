[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitGrade

# Function: getSuitGrade()

> **getSuitGrade**(`suit`, `grade`): [`SuitGrade`](../wiki/equipment.Interface.SuitGrade) \| `null`

Defined in: [src/equipment/suits.ts:145](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/860c1f81e80ff26033100fb28d1cfaccfafd199a/typescript/src/equipment/suits.ts#L145)

Read a suit's stats at one grade.

## Parameters

### suit

[`Suit`](../wiki/equipment.Interface.Suit)

A catalogue suit record.

### grade

`number`

Integer grade `1`–`5`.

## Returns

[`SuitGrade`](../wiki/equipment.Interface.SuitGrade) \| `null`

The frozen grade record, or `null` when that suit has no such grade.

## Throws

If `grade` is not an integer from 1 through 5.

## Example

```ts
import { getSuitByFamily, getSuitGrade } from '@elite-dangerous-almanac/core/equipment/suits';
const suit = getSuitByFamily('utilitysuit');
if (!suit) throw new Error('Maverick Suit is missing');
getSuitGrade(suit, 5)?.modificationSlots; // -> 4
```
