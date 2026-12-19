[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ValidationModule

# Record: ValidationModule

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:225](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L225)

One fitted module reduced to what structural validation reads.

## Constructors

### new ValidationModule()

> **new ValidationModule**(`Slot`, `Symbol`)

#### Parameters

##### Slot

`string`

The mount key, in the input's own spelling.

##### Symbol

`string`

The module symbol.

## Properties

### ExclusionGroup

> **ExclusionGroup**: [`ModuleExclusionGroup`](../wiki/DotNet.Ships.Enumeration.ModuleExclusionGroup)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:234](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L234)

The one-per-ship family this module belongs to, when it belongs to one.

### Fit

> **Fit**: [`ModuleFitProblem`](../wiki/DotNet.Ships.Record.ModuleFitProblem)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:231](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L231)

Why the module does not fit, or `null` when it fits.

### LimitGroup

> **LimitGroup**: [`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:237](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L237)

The per-ship count family this module consumes a place in, when any.

### LimitIncrease

> **LimitIncrease**: [`ModuleLimitIncrease`](../wiki/DotNet.Ships.Record.ModuleLimitIncrease)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:240](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L240)

The per-ship count allowance this module grants, when any.

### RequiresKnownSlot

> **RequiresKnownSlot**: `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:228](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L228)

Whether this entry must name one of the hull's own outfitting mounts.

### Slot

> **Slot**: `string`

The mount key, in the input's own spelling.

### Symbol

> **Symbol**: `string`

The module symbol.

### ThrusterMaxMass

> **ThrusterMaxMass**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:249](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L249)

The mass this module can still move, in tonnes.

#### Remarks

State it on the fitted thrusters and nowhere else, and only where their record carries the figure. It is the top of the thruster mass curve: above it the curve contributes nothing and the ship does not move. A shield generator's curve has a maximum of its own and is no limit on the build's mass.
