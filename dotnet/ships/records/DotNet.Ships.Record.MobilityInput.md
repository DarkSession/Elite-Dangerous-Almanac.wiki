[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / MobilityInput

# Record: MobilityInput

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:68](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L68)

Everything a mobility calculation needs about one loaded ship.

## Remarks

Every figure must be finite and zero or more. The minimum speed must not be above the maximum speed, and each zero-pip rotation rate must run from zero through its four-pip counterpart.

## Constructors

### new MobilityInput()

> **new MobilityInput**(`MinimumSpeed`, `MaximumSpeed`, `Boost`, `MinPitch`, `Pitch`, `MinRoll`, `Roll`, `MinYaw`, `Yaw`, `Mass`)

#### Parameters

##### MinimumSpeed

`double`

The hull's speed at multiplier one and no ENG pips, in metres per second.

##### MaximumSpeed

`double`

The hull's speed at multiplier one and four ENG pips, in metres per second.

##### Boost

`double`

The hull's boost speed at multiplier one, in metres per second.

##### MinPitch

`double`

The hull's pitch rate at no ENG pips, in degrees per second.

##### Pitch

`double`

The hull's pitch rate at four ENG pips, in degrees per second.

##### MinRoll

`double`

The hull's roll rate at no ENG pips, in degrees per second.

##### Roll

`double`

The hull's roll rate at four ENG pips, in degrees per second.

##### MinYaw

`double`

The hull's yaw rate at no ENG pips, in degrees per second.

##### Yaw

`double`

The hull's yaw rate at four ENG pips, in degrees per second.

##### Mass

`double`

The loaded mass, in tonnes: hull, modules, fuel and cargo.

## Properties

### Boost

> **Boost**: `double`

The hull's boost speed at multiplier one, in metres per second.

### Mass

> **Mass**: `double`

The loaded mass, in tonnes: hull, modules, fuel and cargo.

### MaximumSpeed

> **MaximumSpeed**: `double`

The hull's speed at multiplier one and four ENG pips, in metres per second.

### MinimumSpeed

> **MinimumSpeed**: `double`

The hull's speed at multiplier one and no ENG pips, in metres per second.

### MinPitch

> **MinPitch**: `double`

The hull's pitch rate at no ENG pips, in degrees per second.

### MinRoll

> **MinRoll**: `double`

The hull's roll rate at no ENG pips, in degrees per second.

### MinYaw

> **MinYaw**: `double`

The hull's yaw rate at no ENG pips, in degrees per second.

### Pitch

> **Pitch**: `double`

The hull's pitch rate at four ENG pips, in degrees per second.

### Roll

> **Roll**: `double`

The hull's roll rate at four ENG pips, in degrees per second.

### Thrusters

> **Thrusters**: [`ThrusterParams`](../wiki/DotNet.Ships.Record.ThrusterParams)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs:81](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/Mobility.cs#L81)

The fitted thrusters' post-engineering curve, or `null` for none.

### Yaw

> **Yaw**: `double`

The hull's yaw rate at four ENG pips, in degrees per second.
