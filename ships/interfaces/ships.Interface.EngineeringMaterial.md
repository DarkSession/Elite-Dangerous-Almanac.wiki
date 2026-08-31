[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringMaterial

# Interface: EngineeringMaterial

Defined in: [src/ships/engineering.ts:103](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/engineering.ts#L103)

One material an engineering step consumes — a blueprint grade's per-roll cost, an
experimental effect's per-application cost, or a summed total from [sumMaterials](../wiki/ships.Function.sumMaterials).

## Properties

### count

> `readonly` **count**: `number`

Defined in: [src/ships/engineering.ts:112](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/engineering.ts#L112)

How many of this material the step consumes.

***

### name

> `readonly` **name**: `string`

Defined in: [src/ships/engineering.ts:110](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/engineering.ts#L110)

Display name, e.g. `"Chemical Manipulators"`.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/engineering.ts:108](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d1727b683948eb75f355e2de48dd569650fe28d1/typescript/src/ships/engineering.ts#L108)

The material's Frontier symbol, e.g. `"ChemicalManipulators"` — the key into the
`materials` domain (`getMaterialBySymbol`) for its own grade and category.
