[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringMaterial

# Interface: EngineeringMaterial

Defined in: [src/ships/engineering.ts:102](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/engineering.ts#L102)

One material an engineering step consumes — a blueprint grade's per-roll cost, an
experimental effect's per-application cost, or a summed total from [sumMaterials](../wiki/ships.Function.sumMaterials).

## Properties

### count

> `readonly` **count**: `number`

Defined in: [src/ships/engineering.ts:111](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/engineering.ts#L111)

How many of this material the step consumes.

***

### name

> `readonly` **name**: `string`

Defined in: [src/ships/engineering.ts:109](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/engineering.ts#L109)

Display name, e.g. `"Chemical Manipulators"`.

***

### symbol

> `readonly` **symbol**: `string`

Defined in: [src/ships/engineering.ts:107](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/082ae1084a3d71fb5e1342e786101a56dd848b18/typescript/src/ships/engineering.ts#L107)

The material's Frontier symbol, e.g. `"ChemicalManipulators"` — the key into the
`materials` domain (`getMaterialBySymbol`) for its own grade and category.
