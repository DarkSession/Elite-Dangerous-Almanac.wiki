[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / Material

# Interface: Material

Defined in: [src/materials/materials.ts:168](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/materials/materials.ts#L168)

One engineering material and how it is classified.

## Remarks

A `Material` is a plain, frozen value object. `category` is derived from the
catalogue the record lives in. There is no separate rarity field — the `grade` is
the rarity (its [MaterialGrade](../wiki/materials.Enumeration.MaterialGrade) member name is the rarity tier).

## Properties

### category

> `readonly` **category**: [`MaterialCategory`](../wiki/materials.TypeAlias.MaterialCategory)

Defined in: [src/materials/materials.ts:170](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/materials/materials.ts#L170)

Which category this material belongs to.

***

### elementSymbol

> `readonly` **elementSymbol**: `string` \| `null`

Defined in: [src/materials/materials.ts:186](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/materials/materials.ts#L186)

The chemical element symbol for a raw material, e.g. `"Fe"` for Iron.

#### Remarks

Only raw materials — which are chemical elements — have one. Manufactured and
encoded materials are `null`.

***

### grade

> `readonly` **grade**: [`MaterialGrade`](../wiki/materials.Enumeration.MaterialGrade)

Defined in: [src/materials/materials.ts:188](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/materials/materials.ts#L188)

The material grade, 1–5 (raw materials only reach 4) — this is its rarity.

***

### line

> `readonly` **line**: [`MaterialLine`](../wiki/materials.Enumeration.MaterialLine)

Defined in: [src/materials/materials.ts:190](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/materials/materials.ts#L190)

The in-game line (group) this material sits in.

***

### name

> `readonly` **name**: `string`

Defined in: [src/materials/materials.ts:178](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/materials/materials.ts#L178)

Display name, e.g. `"Grid Resistors"`.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/materials/materials.ts:176](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/typescript/src/materials/materials.ts#L176)

Frontier's internal symbol, e.g. `"GridResistors"` — the id the player journal
reports (case-insensitively, so `"gridresistors"` matches). This is the same
field, with the same meaning, as `symbol` on a ship or outfitting module.
