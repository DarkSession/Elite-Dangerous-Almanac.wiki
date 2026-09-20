[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleLimitEntry

# Record: ModuleLimitEntry

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs:11](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs#L11)

The limit facts one fitted module carries.

## Remarks

One module can carry both: it can consume a place and raise the allowance.

## Constructors

### new ModuleLimitEntry()

> **new ModuleLimitEntry**(`LimitGroup?`, `LimitIncrease?`)

#### Parameters

##### LimitGroup

[`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)`?` = `null`

The per-ship count family this module consumes a place in, if any.

##### LimitIncrease

[`ModuleLimitIncrease`](../wiki/DotNet.Ships.Record.ModuleLimitIncrease)`?` = `null`

The allowance increase this module grants, if any.

## Properties

### LimitGroup

> **LimitGroup**: [`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)`?`

The per-ship count family this module consumes a place in, if any.

### LimitIncrease

> **LimitIncrease**: [`ModuleLimitIncrease`](../wiki/DotNet.Ships.Record.ModuleLimitIncrease)`?`

The allowance increase this module grants, if any.

## Methods

### FromModule()

> `static` **FromModule**(`module`): [`ModuleLimitEntry`](../wiki/DotNet.Ships.Record.ModuleLimitEntry)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/203aa0a4b822df96ecba2f6c07d73bebdba8e014/dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs#L19)

Reads the limit facts off a catalogue or fitted module.

#### Parameters

##### module

[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)

The module.

#### Returns

[`ModuleLimitEntry`](../wiki/DotNet.Ships.Record.ModuleLimitEntry)

The entry the module carries.

#### Exceptions

`ArgumentNullException`

`module` is `null`.
