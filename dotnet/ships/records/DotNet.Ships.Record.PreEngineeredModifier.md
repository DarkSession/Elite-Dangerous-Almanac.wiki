[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / PreEngineeredModifier

# Record: PreEngineeredModifier

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs:41](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/PreEngineered.cs#L41)

One hand-set stat change a pre-engineered variant arrives with.

## Remarks

It has the vocabulary of a blueprint feature, without the bounds: a pre-engineered variant is a fixed article rather than a roll.

## Constructors

### new PreEngineeredModifier()

> **new PreEngineeredModifier**(`Label`, `Method`, `Value`)

#### Parameters

##### Label

`string`

The journal modifier label, such as `PowerDraw`.

##### Method

[`ModifierMethod`](../wiki/DotNet.Ships.Enumeration.ModifierMethod)

How the value applies to the base stat.

##### Value

`double`

The modifier value: a fraction for a multiplicative change, an absolute delta for an additive one, and the replacement value for an overwrite.

## Properties

### Label

> **Label**: `string`

The journal modifier label, such as `PowerDraw`.

### Method

> **Method**: [`ModifierMethod`](../wiki/DotNet.Ships.Enumeration.ModifierMethod)

How the value applies to the base stat.

### Value

> **Value**: `double`

The modifier value: a fraction for a multiplicative change, an absolute delta for an additive one, and the replacement value for an overwrite.
