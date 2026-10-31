[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / SlefExportOptions

# Record: SlefExportOptions

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:67](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L67)

The export options, plus the SLEF envelope.

## Constructors

### new SlefExportOptions()

> **new SlefExportOptions**(`Header`)

#### Parameters

##### Header

[`SlefHeader`](../wiki/DotNet.Ships.Record.SlefHeader)

The envelope header identifying the exporting application. SLEF attribution belongs to the application producing the export, not to this calculation library, so a caller supplies it.

## Properties

### Credits

> **Credits**: [`LoadoutCredits`](../wiki/DotNet.Ships.Enumeration.LoadoutCredits)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:79](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L79)

Which credits to quote.

### ExplicitPower

> **ExplicitPower**: `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:76](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L76)

Whether to write an enabled flag and a power band on modules carrying neither.

### Header

> **Header**: [`SlefHeader`](../wiki/DotNet.Ships.Record.SlefHeader)

The envelope header identifying the exporting application. SLEF attribution belongs to the application producing the export, not to this calculation library, so a caller supplies it.

### Indent

> **Indent**: `int`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:70](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L70)

Spaces per indent. Zero, the default, is compact.

### ModuleOrder

> **ModuleOrder**: [`LoadoutModuleOrder`](../wiki/DotNet.Ships.Enumeration.LoadoutModuleOrder)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:73](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L73)

The order to write the modules in.

### Shape

> **Shape**: [`LoadoutExportOptions`](../wiki/DotNet.Ships.Record.LoadoutExportOptions)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L82)

The shape options this envelope carries.
