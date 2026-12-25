[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutImportAction

# Enumeration: LoadoutImportAction

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:4](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L4)

What an import did to one mount, or what reading it took of one.

## Enumeration Members

### Emptied

> **Emptied**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:7](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L7)

An article no catalogue resolves was removed, no stock replacement applying.

### Unfittable

> **Unfittable**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:10](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L10)

An article the game fits to no mount was removed.

### Defaulted

> **Defaulted**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:13](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L13)

The hull's stock article was installed in a mount an import keeps filled.

### UnresolvedEngineering

> **UnresolvedEngineering**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:16](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L16)

A stated recipe could not be rolled, so the module keeps unengineered figures.

### AmbiguousEngineering

> **AmbiguousEngineering**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L19)

An identity-only block was rolled while a catalogued article answers to it too.

### RerolledEngineering

> **RerolledEngineering**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs:22](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutImportOutcome.cs#L22)

A modifier block that moved nothing was replaced by the recipe stated beside it.
