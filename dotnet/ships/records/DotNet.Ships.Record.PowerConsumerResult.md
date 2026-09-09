[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / PowerConsumerResult

# Record: PowerConsumerResult

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Power.cs:44](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/c2d863da8a319942ea28ae6c77e02b3e2cfe35b2/dotnet/src/EliteDangerousAlmanac/Ships/Power.cs#L44)

One power consumer as normalised for presentation and reconciliation.

## Constructors

### new PowerConsumerResult()

> **new PowerConsumerResult**(`Draw`, `Enabled`, `Priority`, `DeployedOnly`, `Label?`, `Symbol?`)

#### Parameters

##### Draw

`double`

The post-engineering draw, in megawatts.

##### Enabled

`bool`

Whether the module is switched on. Only an enabled module contributes to a total.

##### Priority

`int`

The effective outfitting-panel priority group, from one through five.

##### DeployedOnly

`bool`

Whether the module draws only with the hardpoints deployed.

##### Label

`string?` = `null`

The caller's label, normally the fitted module's exact journal slot key.

##### Symbol

`string?` = `null`

The module symbol, where the caller supplied one.

## Properties

### DeployedOnly

> **DeployedOnly**: `bool`

Whether the module draws only with the hardpoints deployed.

### Draw

> **Draw**: `double`

The post-engineering draw, in megawatts.

### Enabled

> **Enabled**: `bool`

Whether the module is switched on. Only an enabled module contributes to a total.

### Label

> **Label**: `string?`

The caller's label, normally the fitted module's exact journal slot key.

### Priority

> **Priority**: `int`

The effective outfitting-panel priority group, from one through five.

### Symbol

> **Symbol**: `string?`

The module symbol, where the caller supplied one.
