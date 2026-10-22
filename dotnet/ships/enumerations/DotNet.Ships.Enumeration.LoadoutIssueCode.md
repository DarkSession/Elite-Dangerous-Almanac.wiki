[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / LoadoutIssueCode

# Enumeration: LoadoutIssueCode

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:16](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L16)

Why a loadout is invalid or incomplete.

## Remarks

[`DuplicateSlot`](../wiki/DotNet.Ships.Enumeration.LoadoutIssueCode#duplicateslot) and [`MissingRequiredSlot`](../wiki/DotNet.Ships.Enumeration.LoadoutIssueCode#missingrequiredslot) only ever come from validating a module list a caller assembled. A build reports neither: it is keyed by mount and it refuses a repeated one, and it fills its fixed mounts from the hull defaults.

## Enumeration Members

### DuplicateSlot

> **DuplicateSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:19](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L19)

Two entries name the same mount.

### UnknownSlot

> **UnknownSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:22](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L22)

An entry names a mount the hull does not have.

### MissingRequiredSlot

> **MissingRequiredSlot**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L25)

An operational build keeps this mount filled, and it is empty.

### IncompatibleModule

> **IncompatibleModule**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:28](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L28)

The module does not fit the mount it is in.

### DuplicateExclusiveModule

> **DuplicateExclusiveModule**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L31)

Two fitted modules share a one-per-ship family.

### ModuleLimitExceeded

> **ModuleLimitExceeded**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L34)

A per-ship module-count allowance is over-filled.

### ThrusterMassExceeded

> **ThrusterMassExceeded**

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/LoadoutValidation.cs#L37)

The ship weighs more than its own thrusters are rated to move.
