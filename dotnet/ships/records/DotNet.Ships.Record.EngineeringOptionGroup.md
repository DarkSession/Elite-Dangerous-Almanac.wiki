[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / EngineeringOptionGroup

# Record: EngineeringOptionGroup

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/EngineeringOptions.cs:17](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/dotnet/src/EliteDangerousAlmanac/Ships/EngineeringOptions.cs#L17)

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
