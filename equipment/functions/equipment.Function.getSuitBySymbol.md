[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / getSuitBySymbol

# Function: getSuitBySymbol()

> **getSuitBySymbol**(`symbol`): `Readonly`\<\{ `grade`: [`EquipmentGrade`](../wiki/equipment.TypeAlias.EquipmentGrade); `suit`: [`Suit`](../wiki/equipment.Interface.Suit); \}\> \| `null`

Defined in: [src/equipment/suits.ts:123](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/equipment/suits.ts#L123)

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
