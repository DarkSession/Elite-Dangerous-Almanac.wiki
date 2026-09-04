[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitByName

# Function: getSuitByName()

> **getSuitByName**(`name`): [`Suit`](../wiki/equipment.Interface.Suit) \| `null`

Defined in: [src/equipment/suits.ts:212](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/4f6f99f8e5ae83f15583fd3ddd565a8e134c3eec/typescript/src/equipment/suits.ts#L212)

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
