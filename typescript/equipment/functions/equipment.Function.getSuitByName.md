[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitByName

# Function: getSuitByName()

> **getSuitByName**(`name`): [`Suit`](../wiki/equipment.Interface.Suit) \| `null`

Defined in: [src/equipment/suits.ts:212](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/typescript/src/equipment/suits.ts#L212)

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
