[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / DefaultLoadout

# Record: DefaultLoadout

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/DefaultLoadouts.cs:20](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/dotnet/src/EliteDangerousAlmanac/Ships/DefaultLoadouts.cs#L20)

A hull's ready-to-fly module fit, as the shipyard supplies it.

## Constructors

### new DefaultLoadout()

> **new DefaultLoadout**(`Symbol`, `Modules`)

#### Parameters

##### Symbol

`string`

The Frontier hull symbol.

##### Modules

`IReadOnlyList<`[`DefaultLoadoutModule`](../wiki/DotNet.Ships.Record.DefaultLoadoutModule)`>`

The fitted modules in outfitting-panel order. An empty optional, hardpoint or utility mount is left out. The armour, the seven core internals, the planetary approach suite and the built-in cargo hatch are always present.

## Properties

### Modules

> **Modules**: `IReadOnlyList<`[`DefaultLoadoutModule`](../wiki/DotNet.Ships.Record.DefaultLoadoutModule)`>`

The fitted modules in outfitting-panel order. An empty optional, hardpoint or utility mount is left out. The armour, the seven core internals, the planetary approach suite and the built-in cargo hatch are always present.

### Symbol

> **Symbol**: `string`

The Frontier hull symbol.
