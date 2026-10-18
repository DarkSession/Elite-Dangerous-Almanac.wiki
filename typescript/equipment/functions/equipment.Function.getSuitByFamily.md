[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitByFamily

# Function: getSuitByFamily()

> **getSuitByFamily**(`family`): [`Suit`](../wiki/equipment.Interface.Suit) \| `null`

Defined in: [src/equipment/suits.ts:194](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/typescript/src/equipment/suits.ts#L194)

Look up a suit model by its grade-independent family, case-insensitively.

## Parameters

### family

`string`

Family such as `"utilitysuit"`, matched case-insensitively after
trimming surrounding whitespace.

## Returns

[`Suit`](../wiki/equipment.Interface.Suit) \| `null`

The frozen suit record, or `null` when unknown.

## Throws

If `family` is present and not a string. A nullish family is a
miss, answered like an unrecognised one.

## Example

```ts
import { getSuitByFamily } from '@elite-dangerous-almanac/core/equipment/suits';
getSuitByFamily('utilitysuit')?.name; // -> 'Maverick Suit'
```
