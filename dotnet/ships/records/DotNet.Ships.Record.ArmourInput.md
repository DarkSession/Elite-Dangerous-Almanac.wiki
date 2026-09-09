[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ArmourInput

# Record: ArmourInput

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs:42](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs#L42)

Everything an armour calculation needs about a build.

## Constructors

### new ArmourInput()

> **new ArmourInput**(`BaseArmour`, `Bulkhead?`, `Reinforcements?`, `ModuleReinforcements?`)

#### Parameters

##### BaseArmour

`double`

The hull's base armour, in hull points.

##### Bulkhead

[`BulkheadParams`](../wiki/DotNet.Ships.Record.BulkheadParams)`?` = `null`

The fitted bulkhead. An absent bulkhead means no armour bonus and no resistances, so the hull reports its bare base armour. No ship in the game flies like that, so pass the hull's own stock armour record to model one that does.

##### Reinforcements

`IReadOnlyList<`[`HullReinforcementParams`](../wiki/DotNet.Ships.Record.HullReinforcementParams)`>?` = `null`

Each fitted, powered hull reinforcement package.

##### ModuleReinforcements

`IReadOnlyList<`[`ModuleReinforcementParams`](../wiki/DotNet.Ships.Record.ModuleReinforcementParams)`>?` = `null`

Each fitted, powered module reinforcement package.

## Properties

### BaseArmour

> **BaseArmour**: `double`

The hull's base armour, in hull points.

### Bulkhead

> **Bulkhead**: [`BulkheadParams`](../wiki/DotNet.Ships.Record.BulkheadParams)`?`

The fitted bulkhead. An absent bulkhead means no armour bonus and no resistances, so the hull reports its bare base armour. No ship in the game flies like that, so pass the hull's own stock armour record to model one that does.

### ModuleReinforcements

> **ModuleReinforcements**: `IReadOnlyList<`[`ModuleReinforcementParams`](../wiki/DotNet.Ships.Record.ModuleReinforcementParams)`>?`

Each fitted, powered module reinforcement package.

### Reinforcements

> **Reinforcements**: `IReadOnlyList<`[`HullReinforcementParams`](../wiki/DotNet.Ships.Record.HullReinforcementParams)`>?`

Each fitted, powered hull reinforcement package.
