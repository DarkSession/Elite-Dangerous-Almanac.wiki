[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / Blueprint

# Interface: Blueprint

Defined in: [src/ships/engineering.ts:174](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/engineering.ts#L174)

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

Defined in: [src/ships/engineering.ts:178](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/engineering.ts#L178)

The blueprint's grades, keyed by grade number as a string (`"1"`–`"5"`).

***

### name

> `readonly` **name**: `string`

Defined in: [src/ships/engineering.ts:176](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/engineering.ts#L176)

The in-game display name, e.g. `"Increased range"`, `"Fuel Scoop — Scoop rate enhanced"`.
