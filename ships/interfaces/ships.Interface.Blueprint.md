[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / Blueprint

# Interface: Blueprint

Defined in: [src/ships/engineering.ts:175](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/engineering.ts#L175)

One engineering blueprint — its in-game display name and its per-grade data.

## Remarks

A blueprint is keyed in [BLUEPRINTS](../wiki/ships.Variable.BLUEPRINTS) by its Frontier symbol; this is the record
that key maps to. Each member of `grades` carries modifier `features` and an optional
converted damage distribution (a blueprint need not define every grade `1`–`5`). A
journal id shared by two recipes is resolved against the fitted module by
`resolveBlueprintForModule` in `ships/blueprint-journal`.

## Properties

### grades

> `readonly` **grades**: [`BlueprintGrades`](../wiki/ships.TypeAlias.BlueprintGrades)

Defined in: [src/ships/engineering.ts:179](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/engineering.ts#L179)

The blueprint's grades, keyed by grade number as a string (`"1"`–`"5"`).

***

### name

> `readonly` **name**: `string`

Defined in: [src/ships/engineering.ts:177](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/49a59a9bc14f81b86bcf1415af9e65d544b609d8/typescript/src/ships/engineering.ts#L177)

The in-game display name, e.g. `"Increased range"`, `"Fuel Scoop — Scoop rate enhanced"`.
