[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / Armour

# Class: Armour

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs:89](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs#L89)

The hull's hit points and the resistances that decide how far they go.

## Remarks

A hull starts from its base armour, which the fitted bulkhead multiplies, and each hull reinforcement package adds a flat number of hit points on top. The bulkhead also sets the hull's four resistances, which the reinforcement packages stack onto with diminishing returns. A module reinforcement package protects the modules rather than the hull, and is reported separately.

This type holds no data. The reference implementation is EDCD coriolis, and the algorithm is ported as fact rather than as code; see `ATTRIBUTIONS.md` for credit and licence terms.

## Methods

### Metrics()

> `static` **Metrics**(`input`): [`ArmourMetrics`](../wiki/DotNet.Ships.Record.ArmourMetrics)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs:98](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs#L98)

Everything an outfitting screen shows about a build's armour.

#### Parameters

##### input

[`ArmourInput`](../wiki/DotNet.Ships.Record.ArmourInput)

The hull's base armour, the fitted bulkhead, and any hull and module reinforcement packages.

#### Returns

[`ArmourMetrics`](../wiki/DotNet.Ships.Record.ArmourMetrics)

The build's armour.

#### Exceptions

`ArgumentNullException`

`input` is `null`.
