[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitBySymbol

# Function: getSuitBySymbol()

> **getSuitBySymbol**(`symbol`): `Readonly`\<\{ `grade`: [`EquipmentGrade`](../wiki/equipment.TypeAlias.EquipmentGrade); `suit`: [`Suit`](../wiki/equipment.Interface.Suit); \}\> \| `null`

Defined in: [src/equipment/suits.ts:230](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/typescript/src/equipment/suits.ts#L230)

Resolve the grade-specific Frontier item symbol reported by journal suit events.

## Parameters

### symbol

`string`

Item symbol such as `"utilitysuit_class3"`, matched
case-insensitively after trimming surrounding whitespace.

## Returns

`Readonly`\<\{ `grade`: [`EquipmentGrade`](../wiki/equipment.TypeAlias.EquipmentGrade); `suit`: [`Suit`](../wiki/equipment.Interface.Suit); \}\> \| `null`

The owning suit and its numeric grade, or `null` when unknown.

## Throws

If `symbol` is present and not a string. A nullish symbol is a
miss, answered like an unrecognised one.

## Example

```ts
import { getSuitBySymbol } from '@elite-dangerous-almanac/core/equipment/suits';
getSuitBySymbol('utilitysuit_class3')?.grade; // -> 3
```
