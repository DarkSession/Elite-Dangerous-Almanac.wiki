[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / Material

# Interface: Material

Defined in: [src/materials/materials.ts:165](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/materials/materials.ts#L165)

One engineering material and how it is classified.

## Remarks

A `Material` is a plain, frozen value object. `category` is derived from the
catalogue the record lives in. There is no separate rarity field — the `grade` is
the rarity (its [MaterialGrade](../wiki/materials.Enumeration.MaterialGrade) member name is the rarity tier).

## Properties

### category

> `readonly` **category**: [`MaterialCategory`](../wiki/materials.TypeAlias.MaterialCategory)

Defined in: [src/materials/materials.ts:167](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/materials/materials.ts#L167)

Which category this material belongs to.

***

### elementSymbol

> `readonly` **elementSymbol**: `string` \| `null`

Defined in: [src/materials/materials.ts:183](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/materials/materials.ts#L183)

The chemical element symbol for a raw material, e.g. `"Fe"` for Iron.

#### Remarks

Only raw materials — which are chemical elements — have one. Manufactured and
encoded materials are `null`.

***

### grade

> `readonly` **grade**: [`MaterialGrade`](../wiki/materials.Enumeration.MaterialGrade)

Defined in: [src/materials/materials.ts:185](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/materials/materials.ts#L185)

The material grade, 1–5 (raw materials only reach 4) — this is its rarity.

***

### line

> `readonly` **line**: [`MaterialLine`](../wiki/materials.Enumeration.MaterialLine)

Defined in: [src/materials/materials.ts:187](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/materials/materials.ts#L187)

The in-game line (group) this material sits in.

***

### name

> `readonly` **name**: `string`

Defined in: [src/materials/materials.ts:175](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/materials/materials.ts#L175)

Display name, e.g. `"Grid Resistors"`.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/materials/materials.ts:173](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/materials/materials.ts#L173)

Frontier's internal symbol, e.g. `"GridResistors"` — the id the player journal
reports (case-insensitively, so `"gridresistors"` matches). This is the same
field, with the same meaning, as `symbol` on a ship or outfitting module.
