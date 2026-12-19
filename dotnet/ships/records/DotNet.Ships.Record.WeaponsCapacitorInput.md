[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / WeaponsCapacitorInput

# Record: WeaponsCapacitorInput

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/WeaponsCapacitor.cs:13](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/WeaponsCapacitor.cs#L13)

Everything a weapons-capacitor calculation needs about one firing load.

## Remarks

Every figure must be finite and zero or more.

## Constructors

### new WeaponsCapacitorInput()

> **new WeaponsCapacitorInput**(`WeaponsCapacity`, `WeaponsRecharge`, `SustainedEnergyPerSecond`)

#### Parameters

##### WeaponsCapacity

`double`

The WEP-capacitor capacity, in megajoules.

##### WeaponsRecharge

`double`

The four-WEP-pip recharge rate, in megajoules per second.

##### SustainedEnergyPerSecond

`double`

The sustained weapons-capacitor draw, in megajoules per second.

## Properties

### SustainedEnergyPerSecond

> **SustainedEnergyPerSecond**: `double`

The sustained weapons-capacitor draw, in megajoules per second.

### WeaponsCapacity

> **WeaponsCapacity**: `double`

The WEP-capacitor capacity, in megajoules.

### WeaponsRecharge

> **WeaponsRecharge**: `double`

The four-WEP-pip recharge rate, in megajoules per second.
