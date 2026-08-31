[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / MaterialGrade

# Enumeration: MaterialGrade

Defined in: [src/materials/materials.ts:81](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/materials/materials.ts#L81)

A material grade, 1–5. **A material's grade is its rarity** — the members are named
for the rarity each grade denotes, so there is no separate rarity field.

## Remarks

Raw materials only reach [MaterialGrade.Rare](#rare) (4); grade 5 appears in the
manufactured and encoded categories only. The numeric values match Frontier's own
grading, so a `MaterialGrade` compares equal to the plain number (`grade === 5`).
The member name is the rarity — read it with `MaterialGrade[grade]` (`"VeryCommon"`)
if you need a string.

## Enumeration Members

### Common

> **Common**: `2`

Defined in: [src/materials/materials.ts:85](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/materials/materials.ts#L85)

Grade 2 — Common.

***

### Rare

> **Rare**: `4`

Defined in: [src/materials/materials.ts:89](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/materials/materials.ts#L89)

Grade 4 — Rare. The highest grade a raw element reaches.

***

### Standard

> **Standard**: `3`

Defined in: [src/materials/materials.ts:87](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/materials/materials.ts#L87)

Grade 3 — Standard.

***

### VeryCommon

> **VeryCommon**: `1`

Defined in: [src/materials/materials.ts:83](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/materials/materials.ts#L83)

Grade 1 — Very Common.

***

### VeryRare

> **VeryRare**: `5`

Defined in: [src/materials/materials.ts:91](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/1ae5d4fd8bcfd0b69c419a2e2d9eb92d351c4ff4/typescript/src/materials/materials.ts#L91)

Grade 5 — Very Rare. Manufactured and encoded materials only.
