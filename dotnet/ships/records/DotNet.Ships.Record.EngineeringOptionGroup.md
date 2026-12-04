[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / EngineeringOptionGroup

# Record: EngineeringOptionGroup

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/EngineeringOptions.cs:17](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/EngineeringOptions.cs#L17)

What one group of modules can be engineered with.

## Remarks

A group carries no display name, because the game has no engineering-group label to carry: an engineering menu is headed by the module's own outfitting family. Name a group by naming that family.

## Constructors

### new EngineeringOptionGroup()

> **new EngineeringOptionGroup**(`Blueprints`, `Experimentals`)

#### Parameters

##### Blueprints

`IReadOnlyList<string>`

The blueprint identifiers the group accepts.

##### Experimentals

`IReadOnlyList<string>`

The experimental-effect identifiers the group accepts.

## Properties

### Blueprints

> **Blueprints**: `IReadOnlyList<string>`

The blueprint identifiers the group accepts.

### Experimentals

> **Experimentals**: `IReadOnlyList<string>`

The experimental-effect identifiers the group accepts.
