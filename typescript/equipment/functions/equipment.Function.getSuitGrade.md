[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitGrade

# Function: getSuitGrade()

> **getSuitGrade**(`suit`, `grade`): [`SuitGrade`](../wiki/equipment.Interface.SuitGrade) \| `null`

Defined in: [src/equipment/suits.ts:252](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/typescript/src/equipment/suits.ts#L252)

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
