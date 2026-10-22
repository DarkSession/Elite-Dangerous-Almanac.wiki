[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BuildWeaponMetrics

# Record: BuildWeaponMetrics

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs:161](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/18dbad9634d38f1d56a777a4ca5e012a99cbfecf/dotnet/src/EliteDangerousAlmanac/Ships/BuildMetrics.cs#L161)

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
