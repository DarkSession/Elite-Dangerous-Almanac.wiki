[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ValidationModule

# Record: ValidationModule

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:230](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L230)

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

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:239](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L239)

The one-per-ship family this module belongs to, when it belongs to one.

### Fit

> **Fit**: [`ModuleFitProblem`](../wiki/DotNet.Ships.Record.ModuleFitProblem)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:236](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L236)

Why the module does not fit, or `null` when it fits.

### LimitGroup

> **LimitGroup**: [`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:242](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L242)

The per-ship count family this module consumes a place in, when any.

### LimitIncrease

> **LimitIncrease**: [`ModuleLimitIncrease`](../wiki/DotNet.Ships.Record.ModuleLimitIncrease)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:245](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L245)

The per-ship count allowance this module grants, when any.

### RequiresKnownSlot

> **RequiresKnownSlot**: `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:233](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L233)

Whether this entry must name one of the hull's own outfitting mounts.

### Slot

> **Slot**: `string`

The mount key, in the input's own spelling.

### Symbol

> **Symbol**: `string`

The module symbol.

### ThrusterMaxMass

> **ThrusterMaxMass**: `double?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:254](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L254)

The mass this module can still move, in tonnes.

#### Remarks

State it on the fitted thrusters and nowhere else, and only where their record carries the figure. It is the top of the thruster mass curve: above it the curve contributes nothing and the ship does not move. A shield generator's curve has a maximum of its own and is no limit on the build's mass.
