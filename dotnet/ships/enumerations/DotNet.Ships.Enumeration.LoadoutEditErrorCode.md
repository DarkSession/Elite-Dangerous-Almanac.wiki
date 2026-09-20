[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutEditErrorCode

# Enumeration: LoadoutEditErrorCode

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:7](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L7)

Why the hull or the build refused an edit.

## Enumeration Members

### ImmutableSlot

> **ImmutableSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:10](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L10)

The mount is the cargo hatch, which no edit fills or empties.

### RequiredSlot

> **RequiredSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:13](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L13)

The mount is armour or a core internal, which an operational build keeps filled.

### IncompatibleModule

> **IncompatibleModule**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:16](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L16)

The module does not fit the mount.

### DuplicateExclusiveModule

> **DuplicateExclusiveModule**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L19)

The build already fits a module of the same one-per-ship family.

### ModuleLimitExceeded

> **ModuleLimitExceeded**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:22](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L22)

The module would take the build beyond its current allowance.
