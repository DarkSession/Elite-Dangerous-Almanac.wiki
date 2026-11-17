[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BuildWeaponMetrics

# Record: BuildWeaponMetrics

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:161](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L161)

A build's firepower: every fitted weapon, and the totals across the enabled ones.

## Constructors

### new BuildWeaponMetrics()

> **new BuildWeaponMetrics**(`Weapons`, `Total`)

#### Parameters

##### Weapons

`IReadOnlyList<`[`FittedWeaponMetrics`](../wiki/DotNet.Ships.Record.FittedWeaponMetrics)`>`

Every fitted weapon in the hull's mount order. A weapon in a mount the layout does not name follows the named ones in its own source order.

##### Total

[`WeaponTotals`](../wiki/DotNet.Ships.Record.WeaponTotals)

The totals across the enabled weapons.

## Properties

### Total

> **Total**: [`WeaponTotals`](../wiki/DotNet.Ships.Record.WeaponTotals)

The totals across the enabled weapons.

### Weapons

> **Weapons**: `IReadOnlyList<`[`FittedWeaponMetrics`](../wiki/DotNet.Ships.Record.FittedWeaponMetrics)`>`

Every fitted weapon in the hull's mount order. A weapon in a mount the layout does not name follows the named ones in its own source order.
