[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleFitProblem

# Record: ModuleFitProblem

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:122](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L122)

Why a module does not fit a mount, and the figures behind the reason.

## Constructors

### new ModuleFitProblem()

> **new ModuleFitProblem**(`Constraint`, `Message`)

#### Parameters

##### Constraint

[`ModuleFitConstraint`](../wiki/DotNet.Ships.Enumeration.ModuleFitConstraint)

Which rule the fit breaks.

##### Message

`string`

The English reading of that rule for this module and mount.

## Properties

### AllowedShipNames

> **AllowedShipNames**: `IReadOnlyList<string>?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:152](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L152)

The hulls a restricted module is sold for, by name, in the module's own order.

### AllowedShipSymbols

> **AllowedShipSymbols**: `IReadOnlyList<string>?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:155](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L155)

The same hulls by symbol, in the same order.

### ArmourShipName

> **ArmourShipName**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:140](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L140)

The hull the armour belongs to, by name.

### ArmourShipSymbol

> **ArmourShipSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:143](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L143)

The hull the armour belongs to, by symbol, when the name resolves to one.

### Constraint

> **Constraint**: [`ModuleFitConstraint`](../wiki/DotNet.Ships.Enumeration.ModuleFitConstraint)

Which rule the fit breaks.

### Message

> **Message**: `string`

The English reading of that rule for this module and mount.

### ModuleClass

> **ModuleClass**: `int?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:134](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L134)

The module's own class.

### ModuleSlot

> **ModuleSlot**: [`ModuleSlot`](../wiki/DotNet.Ships.Enumeration.ModuleSlot)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:131](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L131)

The one fixed mount the module fills, when it fills one.

### RequiredCore

> **RequiredCore**: [`CoreSlotType`](../wiki/DotNet.Ships.Enumeration.CoreSlotType)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:128](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L128)

The core function the mount takes.

### Restriction

> **Restriction**: [`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:125](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L125)

The family the mount or the module reserves itself for.

### ShipName

> **ShipName**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:149](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L149)

The hull being fitted, by name, when the symbol resolves to one.

### ShipSymbol

> **ShipSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:146](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L146)

The hull being fitted, by symbol.

### SlotSize

> **SlotSize**: `int?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:137](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/26dbc82705a7d3e22dfaf477628d6e0cc2fe89f8/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L137)

The mount's class.
