[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutExportOptions

# Record: LoadoutExportOptions

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:43](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L43)

How to shape a build on the way out.

## Remarks

Each figure a source purchase quotes stays pinned to what it was paid for, so a fit that stops matching the capture narrows the export rather than staling it: a swapped mount exports unpriced, and the modules value and the rebuy go once any priced module has been swapped or removed, or a core internal was stocked at import. The hull price names no mount and always stands.

## Properties

### Credits

> **Credits**: [`LoadoutCredits`](../wiki/DotNet.Ships.Enumeration.LoadoutCredits)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L59)

Which credits to quote.

### ExplicitPower

> **ExplicitPower**: `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:56](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L56)

Whether to write an enabled flag and a power band on modules that carry neither, as a journal always does and a build assembled here never does.

#### Remarks

It is off by default, following SLEF's rule to require what is necessary and not force the rest.

### ModuleOrder

> **ModuleOrder**: [`LoadoutModuleOrder`](../wiki/DotNet.Ships.Enumeration.LoadoutModuleOrder)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs:46](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutExportOptions.cs#L46)

The order to write the modules in.
