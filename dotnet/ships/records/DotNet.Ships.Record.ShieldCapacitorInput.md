[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ShieldCapacitorInput

# Record: ShieldCapacitorInput

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldCapacitor.cs:11](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/ShieldCapacitor.cs#L11)

Everything a SYS-capacitor calculation needs about one raised shield.

## Constructors

### new ShieldCapacitorInput()

> **new ShieldCapacitorInput**(`Strength`, `Resistances`, `SystemsCapacity`, `SystemsRecharge`)

#### Parameters

##### Strength

`double`

The shield's total strength, in megajoules.

##### Resistances

[`DamageTypeValues`](../wiki/DotNet.Ships.Record.DamageTypeValues)

The shield's own stacked resistances, pip-free, each a finite fraction.

##### SystemsCapacity

`double`

The SYS-capacitor capacity, in megajoules.

##### SystemsRecharge

`double`

The four-SYS-pip recharge rate, in megajoules per second.

## Properties

### Resistances

> **Resistances**: [`DamageTypeValues`](../wiki/DotNet.Ships.Record.DamageTypeValues)

The shield's own stacked resistances, pip-free, each a finite fraction.

### Strength

> **Strength**: `double`

The shield's total strength, in megajoules.

### SystemsCapacity

> **SystemsCapacity**: `double`

The SYS-capacitor capacity, in megajoules.

### SystemsRecharge

> **SystemsRecharge**: `double`

The four-SYS-pip recharge rate, in megajoules per second.

## Methods

### For()

> `static` **For**(`shields`, `systemsCapacity`, `systemsRecharge`): [`ShieldCapacitorInput`](../wiki/DotNet.Ships.Record.ShieldCapacitorInput)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldCapacitor.cs:23](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/816a83984173bfb813c61b9aa24775415896464e/dotnet/src/EliteDangerousAlmanac/Ships/ShieldCapacitor.cs#L23)

The bare shield a build already holds, with the distributor's SYS figures.

#### Parameters

##### shields

[`ShieldMetrics`](../wiki/DotNet.Ships.Record.ShieldMetrics)

The pip-free shield metrics.

##### systemsCapacity

`double`

The SYS-capacitor capacity, in megajoules.

##### systemsRecharge

`double`

The four-SYS-pip recharge rate, in megajoules per second.

#### Returns

[`ShieldCapacitorInput`](../wiki/DotNet.Ships.Record.ShieldCapacitorInput)

The input, so the two halves compose without a hand-written adapter.

#### Exceptions

`ArgumentNullException`

`shields` is `null`.
