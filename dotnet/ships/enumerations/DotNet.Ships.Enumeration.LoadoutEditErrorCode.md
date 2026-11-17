[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutEditErrorCode

# Enumeration: LoadoutEditErrorCode

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:7](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L7)

Why the hull or the build refused an edit.

## Enumeration Members

### ImmutableSlot

> **ImmutableSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:10](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L10)

The mount is the cargo hatch, which no edit fills or empties.

### RequiredSlot

> **RequiredSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:13](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L13)

The mount is armour or a core internal, which an operational build keeps filled.

### IncompatibleModule

> **IncompatibleModule**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:16](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L16)

The module does not fit the mount.

### DuplicateExclusiveModule

> **DuplicateExclusiveModule**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L19)

The build already fits a module of the same one-per-ship family.

### ModuleLimitExceeded

> **ModuleLimitExceeded**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs:22](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutEditing.cs#L22)

The module would take the build beyond its current allowance.
