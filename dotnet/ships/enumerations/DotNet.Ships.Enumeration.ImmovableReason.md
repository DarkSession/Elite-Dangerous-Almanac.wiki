[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ImmovableReason

# Enumeration: ImmovableReason

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs:4](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs#L4)

Why a hull mount cannot be emptied.

## Enumeration Members

### CargoHatch

> **CargoHatch**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs:7](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs#L7)

The built-in cargo hatch, which every hull carries and no edit removes.

### RequiredSlot

> **RequiredSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs:10](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs#L10)

An armour or core-internal mount, which an operational build keeps filled.

### ModuleLimit

> **ModuleLimit**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs:16](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutSlot.cs#L16)

Emptying the mount would drop an allowance-increasing module and leave the build over a per-ship module limit.
