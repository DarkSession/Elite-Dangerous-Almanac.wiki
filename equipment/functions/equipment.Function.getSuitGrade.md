[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitGrade

# Function: getSuitGrade()

> **getSuitGrade**(`suit`, `grade`): [`SuitGrade`](../wiki/equipment.Interface.SuitGrade) \| `null`

Defined in: [src/equipment/suits.ts:216](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/40b790df6d92478cd14b11d841a667b66544e10f/typescript/src/equipment/suits.ts#L216)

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
