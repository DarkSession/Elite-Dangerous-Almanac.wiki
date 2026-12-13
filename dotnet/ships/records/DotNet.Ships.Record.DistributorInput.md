[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / DistributorInput

# Record: DistributorInput

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs:17](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs#L17)

Everything a distributor calculation needs about one power distributor.

## Remarks

Every capacity and recharge rate must be finite and zero or more. Each pip allocation runs from zero through four, may be fractional, and defaults to four.

## Constructors

### new DistributorInput()

> **new DistributorInput**(`SystemsCapacity`, `SystemsRecharge`, `EnginesCapacity`, `EnginesRecharge`, `WeaponsCapacity`, `WeaponsRecharge`)

#### Parameters

##### SystemsCapacity

`double`

The SYS-capacitor capacity, in megajoules.

##### SystemsRecharge

`double`

The four-SYS-pip recharge rate, in megajoules per second.

##### EnginesCapacity

`double`

The ENG-capacitor capacity, in megajoules.

##### EnginesRecharge

`double`

The four-ENG-pip recharge rate, in megajoules per second.

##### WeaponsCapacity

`double`

The WEP-capacitor capacity, in megajoules.

##### WeaponsRecharge

`double`

The four-WEP-pip recharge rate, in megajoules per second.

## Properties

### EnginesCapacity

> **EnginesCapacity**: `double`

The ENG-capacitor capacity, in megajoules.

### EnginesPips

> **EnginesPips**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs#L29)

The pips assigned to ENG, from zero through four.

### EnginesRecharge

> **EnginesRecharge**: `double`

The four-ENG-pip recharge rate, in megajoules per second.

### SystemsCapacity

> **SystemsCapacity**: `double`

The SYS-capacitor capacity, in megajoules.

### SystemsPips

> **SystemsPips**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs:26](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs#L26)

The pips assigned to SYS, from zero through four.

### SystemsRecharge

> **SystemsRecharge**: `double`

The four-SYS-pip recharge rate, in megajoules per second.

### WeaponsCapacity

> **WeaponsCapacity**: `double`

The WEP-capacitor capacity, in megajoules.

### WeaponsPips

> **WeaponsPips**: `double`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs:32](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/219e8325bda2324ac04a863021a6a551cd31a443/dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs#L32)

The pips assigned to WEP, from zero through four.

### WeaponsRecharge

> **WeaponsRecharge**: `double`

The four-WEP-pip recharge rate, in megajoules per second.
