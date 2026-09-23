[EliteDangerousAlmanac](../wiki/DotNet.API) / [Astronomy](../wiki/DotNet.Astronomy) / BodyScanEvent

# Record: BodyScanEvent

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:213](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L213)

One `Scan` line as the player journal writes it.

## Remarks

It states everything [`BodyProperties`](../wiki/DotNet.Astronomy.Record.BodyProperties) carries, and names the body and the system it belongs to besides.

## Properties

### BodyId

> **BodyId**: `int`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:225](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L225)

The body's identifier within its system.

### BodyName

> **BodyName**: `string`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:221](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L221)

The body's own name, such as `Sol 5 a`.

### DistanceFromArrivalLS

> **DistanceFromArrivalLS**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:237](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L237)

The distance from the arrival star, in light seconds.

### Parents

> **Parents**: `IReadOnlyList<`[`BodyParent`](../wiki/DotNet.Astronomy.Record.BodyParent)`>?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:241](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L241)

The chain from the body outwards, nearest parent first.

### ScanType

> **ScanType**: `string`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:217](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L217)

The kind of scan, such as `Detailed`.

### StarSystem

> **StarSystem**: `string`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:229](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L229)

The system's own name.

### SystemAddress

> **SystemAddress**: `ulong`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:233](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L233)

The system's address.

### WasDiscovered

> **WasDiscovered**: `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:245](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L245)

Whether another Commander had already discovered the body.

### WasFootfalled

> **WasFootfalled**: `bool?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:253](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L253)

Whether another Commander had already walked on the body.

### WasMapped

> **WasMapped**: `bool`

Defined in: [dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs:249](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/506fbc1908b1bcd39ddc3081ca58bb4309e4b8c9/dotnet/src/EliteDangerousAlmanac/Astronomy/BodyScan.cs#L249)

Whether another Commander had already mapped the body.
