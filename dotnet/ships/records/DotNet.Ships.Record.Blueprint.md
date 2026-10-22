[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / Blueprint

# Record: Blueprint

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/Engineering.cs#L94)

One engineering blueprint: its in-game display name and its per-grade data.

## Constructors

### new Blueprint()

> **new Blueprint**(`Name`, `Grades`)

#### Parameters

##### Name

`string`

The in-game display name, such as `Increased range`. It is the short modifier label rather than the full outfitting-panel string.

##### Grades

`IReadOnlyDictionary<int, `[`BlueprintGrade`](../wiki/DotNet.Ships.Record.BlueprintGrade)`>`

The blueprint's grades, keyed by grade number, 1 through 5. A blueprint need not define every grade.

## Properties

### Grades

> **Grades**: `IReadOnlyDictionary<int, `[`BlueprintGrade`](../wiki/DotNet.Ships.Record.BlueprintGrade)`>`

The blueprint's grades, keyed by grade number, 1 through 5. A blueprint need not define every grade.

### Name

> **Name**: `string`

The in-game display name, such as `Increased range`. It is the short modifier label rather than the full outfitting-panel string.
