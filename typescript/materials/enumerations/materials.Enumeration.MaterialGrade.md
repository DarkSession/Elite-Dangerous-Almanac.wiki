[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / MaterialGrade

# Enumeration: MaterialGrade

Defined in: [src/materials/materials.ts:84](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/materials/materials.ts#L84)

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

Defined in: [src/materials/materials.ts:88](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/materials/materials.ts#L88)

Grade 2 — Common.

***

### Rare

> **Rare**: `4`

Defined in: [src/materials/materials.ts:92](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/materials/materials.ts#L92)

Grade 4 — Rare. The highest grade a raw element reaches.

***

### Standard

> **Standard**: `3`

Defined in: [src/materials/materials.ts:90](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/materials/materials.ts#L90)

Grade 3 — Standard.

***

### VeryCommon

> **VeryCommon**: `1`

Defined in: [src/materials/materials.ts:86](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/materials/materials.ts#L86)

Grade 1 — Very Common.

***

### VeryRare

> **VeryRare**: `5`

Defined in: [src/materials/materials.ts:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/materials/materials.ts#L94)

Grade 5 — Very Rare. Manufactured and encoded materials only.
