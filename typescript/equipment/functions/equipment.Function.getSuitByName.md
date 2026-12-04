[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitByName

# Function: getSuitByName()

> **getSuitByName**(`name`): [`Suit`](../wiki/equipment.Interface.Suit) \| `null`

Defined in: [src/equipment/suits.ts:212](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/equipment/suits.ts#L212)

Look up a suit by its display name, case-insensitively.

## Parameters

### name

`string`

Display name such as `"Maverick Suit"`, matched case-insensitively
after trimming surrounding whitespace.

## Returns

[`Suit`](../wiki/equipment.Interface.Suit) \| `null`

The frozen suit record, or `null` when unknown.

## Throws

If `name` is present and not a string. A nullish name is a miss,
answered like an unrecognised one.

## Example

```ts
import { getSuitByName } from '@elite-dangerous-almanac/core/equipment/suits';
getSuitByName('Maverick Suit')?.family; // -> 'utilitysuit'
```
