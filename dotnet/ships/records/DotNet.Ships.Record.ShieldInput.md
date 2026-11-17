[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ShieldInput

# Record: ShieldInput

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs:99](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs#L99)

Everything a shield calculation needs about a build.

## Constructors

### new ShieldInput()

> **new ShieldInput**(`HullMass`, `BaseShieldStrength`)

#### Parameters

##### HullMass

`double`

The hull's mass, in tonnes, and not the build's unladen mass. Shields scale with the hull alone, so fitted modules and cargo never weaken them.

##### BaseShieldStrength

`double`

The hull's base shield strength, in megajoules.

## Properties

### BaseShieldStrength

> **BaseShieldStrength**: `double`

The hull's base shield strength, in megajoules.

### Boosters

> **Boosters**: `IReadOnlyList<`[`ShieldBoosterParams`](../wiki/DotNet.Ships.Record.ShieldBoosterParams)`>?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs:105](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs#L105)

Each fitted, powered shield booster.

### Generator

> **Generator**: [`ShieldGeneratorParams`](../wiki/DotNet.Ships.Record.ShieldGeneratorParams)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs:102](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs#L102)

The fitted shield generator, or `null` when the build has none.

### HullMass

> **HullMass**: `double`

The hull's mass, in tonnes, and not the build's unladen mass. Shields scale with the hull alone, so fitted modules and cargo never weaken them.

### Reinforcement

> **Reinforcement**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs:115](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/Shields.cs#L115)

The megajoules Guardian shield reinforcement packages add flat, summed.

#### Remarks

This addition is not multiplied by the generator's curve or by the boosters. It is a flat top-up, and it stands alone where the generator's curve contributes nothing, as it does for a hull past the generator's maximum mass. With no generator fitted it is dropped entirely.
