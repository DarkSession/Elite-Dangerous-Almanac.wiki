[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / materialsByGrade

# Function: materialsByGrade()

> **materialsByGrade**(`grade`): [`Material`](../wiki/materials.Interface.Material)[]

Defined in: [src/materials/materials.ts:304](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/materials/materials.ts#L304)

Every material of a given grade, across all three categories, in catalogue order.

## Parameters

### grade

[`MaterialGrade`](../wiki/materials.Enumeration.MaterialGrade)

The grade to match, 1–5 (or a [MaterialGrade](../wiki/materials.Enumeration.MaterialGrade) member). A grade
no material carries matches nothing, the way an unrecognised symbol does.

## Returns

[`Material`](../wiki/materials.Interface.Material)[]

A new array of matches (possibly empty).

## Throws

If `grade` is present and not a number. A nullish `grade` is a
miss, answered the way an unrecognised one is.

## Example

```ts
import { MaterialGrade, materialsByGrade } from '@elite-dangerous-almanac/core/materials/materials';
import { RAW_MATERIALS } from '@elite-dangerous-almanac/core/materials/materials-raw';

materialsByGrade(MaterialGrade.VeryRare).length;                        // -> across every category
RAW_MATERIALS.filter((m) => m.grade === MaterialGrade.Rare).length;     // -> 7, one per raw line
```
