[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BuildWeaponMetrics

# Record: BuildWeaponMetrics

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:161](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/a8fa5c4d6e468ef4716c9b150781f33407d6dfc2/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L161)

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
