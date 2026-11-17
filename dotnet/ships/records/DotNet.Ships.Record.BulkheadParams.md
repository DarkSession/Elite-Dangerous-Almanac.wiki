[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BulkheadParams

# Record: BulkheadParams

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs:14](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Ships/Armour.cs#L14)

The fitted bulkhead's contribution, read straight off its armour module record.

## Constructors

### new BulkheadParams()

> **new BulkheadParams**(`HullBoost?`, `Resistances?`)

#### Parameters

##### HullBoost

`double` = `0`

The armour bonus as a fraction of the hull's base armour, added on top of it. Lightweight alloy's 0.8 means the hull carries 1.8 times its base armour.

##### Resistances

[`DamageTypeValues`](../wiki/DotNet.Ships.Record.DamageTypeValues)`?` = `null`

The bulkhead's own resistances, as fractions. A negative figure is a weakness.

## Properties

### HullBoost

> **HullBoost**: `double`

The armour bonus as a fraction of the hull's base armour, added on top of it. Lightweight alloy's 0.8 means the hull carries 1.8 times its base armour.

### Resistances

> **Resistances**: [`DamageTypeValues`](../wiki/DotNet.Ships.Record.DamageTypeValues)`?`

The bulkhead's own resistances, as fractions. A negative figure is a weakness.
