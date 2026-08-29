[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / MicroResource

# Interface: MicroResource

Defined in: [src/materials/micro-resources.ts:83](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/materials/micro-resources.ts#L83)

One Odyssey micro resource in Frontier's registry.

## Remarks

A pure registry record — it tells you what a micro resource *is* (symbol, name,
category), not where it is found or what it is worth. Unlike the ship-side
[Material](../wiki/materials.Interface.Material), a micro resource has no grade or line.

## Properties

### category

> `readonly` **category**: [`MicroResourceCategory`](../wiki/materials.TypeAlias.MicroResourceCategory)

Defined in: [src/materials/micro-resources.ts:91](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/materials/micro-resources.ts#L91)

Which on-foot inventory the micro resource belongs to.

***

### name

> `readonly` **name**: `string`

Defined in: [src/materials/micro-resources.ts:93](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/materials/micro-resources.ts#L93)

Display name, e.g. `"Graphene"`.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/materials/micro-resources.ts:89](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/materials/micro-resources.ts#L89)

Frontier's internal symbol, e.g. `"graphene"` — the id the player journal
reports (case-insensitively). This is the same field, with the same meaning,
as `symbol` on a ship, module or material.
