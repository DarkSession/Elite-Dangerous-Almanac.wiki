[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / PermitLock

# Record: PermitLock

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/PermitLocks.cs:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/dotnet/src/EliteDangerousAlmanac/Astronomy/PermitLocks.cs#L34)

The permit one system asks for.

## Constructors

### new PermitLock()

> **new PermitLock**(`Kind`, `Name`, `Id64?`)

#### Parameters

##### Kind

[`PermitLockKind`](../wiki/DotNet.Astronomy.Enumeration.PermitLockKind)

Whether the system or its region carries the lock.

##### Name

`string`

The system or the region the lock names.

##### Id64

`ulong?` = `null`

The system's address, where the system itself carries the lock. A region is not a system, so a region lock states none.

## Properties

### Id64

> **Id64**: `ulong?`

The system's address, where the system itself carries the lock. A region is not a system, so a region lock states none.

### Kind

> **Kind**: [`PermitLockKind`](../wiki/DotNet.Astronomy.Enumeration.PermitLockKind)

Whether the system or its region carries the lock.

### Name

> **Name**: `string`

The system or the region the lock names.
