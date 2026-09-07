[@elite-dangerous-almanac/core](../wiki/modules) / [materials](../wiki/materials) / MicroResource

# Interface: MicroResource

Defined in: [src/materials/micro-resources.ts:86](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/materials/micro-resources.ts#L86)

One Odyssey micro resource in Frontier's registry.

## Remarks

A pure registry record — it tells you what a micro resource *is* (symbol, name,
category), not where it is found or what it is worth. Unlike the ship-side
[Material](../wiki/materials.Interface.Material), a micro resource has no grade or line.

## Properties

### category

> `readonly` **category**: [`MicroResourceCategory`](../wiki/materials.TypeAlias.MicroResourceCategory)

Defined in: [src/materials/micro-resources.ts:94](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/materials/micro-resources.ts#L94)

Which on-foot inventory the micro resource belongs to.

***

### name

> `readonly` **name**: `string`

Defined in: [src/materials/micro-resources.ts:96](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/materials/micro-resources.ts#L96)

Display name, e.g. `"Graphene"`.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/materials/micro-resources.ts:92](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6fe37e1df16e3f1cb9427f4bc2f6f74d4f1c45f2/typescript/src/materials/micro-resources.ts#L92)

Frontier's internal symbol, e.g. `"graphene"` — the id the player journal
reports (case-insensitively). This is the same field, with the same meaning,
as `symbol` on a ship, module or material.
