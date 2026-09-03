[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitBySymbol

# Function: getSuitBySymbol()

> **getSuitBySymbol**(`symbol`): `Readonly`\<\{ `grade`: [`EquipmentGrade`](../wiki/equipment.TypeAlias.EquipmentGrade); `suit`: [`Suit`](../wiki/equipment.Interface.Suit); \}\> \| `null`

Defined in: [src/equipment/suits.ts:194](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9bcf8bc40d02fb992133fecd9a9d4bcb80968470/typescript/src/equipment/suits.ts#L194)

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
