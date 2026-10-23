[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleFitProblem

# Record: ModuleFitProblem

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:120](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L120)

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

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:150](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L150)

The hulls a restricted module is sold for, by name, in the module's own order.

### AllowedShipSymbols

> **AllowedShipSymbols**: `IReadOnlyList<string>?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:153](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L153)

The same hulls by symbol, in the same order.

### ArmourShipName

> **ArmourShipName**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:138](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L138)

The hull the armour belongs to, by name.

### ArmourShipSymbol

> **ArmourShipSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:141](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L141)

The hull the armour belongs to, by symbol, when the name resolves to one.

### Constraint

> **Constraint**: [`ModuleFitConstraint`](../wiki/DotNet.Ships.Enumeration.ModuleFitConstraint)

Which rule the fit breaks.

### Message

> **Message**: `string`

The English reading of that rule for this module and mount.

### ModuleClass

> **ModuleClass**: `int?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:132](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L132)

The module's own class.

### ModuleSlot

> **ModuleSlot**: [`ModuleSlot`](../wiki/DotNet.Ships.Enumeration.ModuleSlot)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:129](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L129)

The one fixed mount the module fills, when it fills one.

### RequiredCore

> **RequiredCore**: [`CoreSlotType`](../wiki/DotNet.Ships.Enumeration.CoreSlotType)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:126](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L126)

The core function the mount takes.

### Restriction

> **Restriction**: [`SlotRestriction`](../wiki/DotNet.Ships.Enumeration.SlotRestriction)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:123](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L123)

The family the mount or the module reserves itself for.

### ShipName

> **ShipName**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:147](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L147)

The hull being fitted, by name, when the symbol resolves to one.

### ShipSymbol

> **ShipSymbol**: `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:144](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L144)

The hull being fitted, by symbol.

### SlotSize

> **SlotSize**: `int?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:135](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5c9479ad5934b5c20b53c095566ec3cfe106466a/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L135)

The mount's class.
