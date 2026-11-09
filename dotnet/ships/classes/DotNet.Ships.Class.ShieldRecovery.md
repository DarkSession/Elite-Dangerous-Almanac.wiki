[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ShieldRecovery

# Class: ShieldRecovery

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs:94](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs#L94)

Shield collapse, regeneration and cell-bank aggregation, all data-free.

## Remarks

The recovery timing is ported from EDCD/Coriolis at the revision `data/ships/SOURCES.md` records. See `ATTRIBUTIONS.md` for credit and licence terms.

## Methods

### Metrics()

> `static` **Metrics**(`input`, `systemsPips?`): [`ShieldRecoveryMetrics`](../wiki/DotNet.Ships.Record.ShieldRecoveryMetrics)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs:110](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs#L110)

Calculates shield recovery and regeneration times at one SYS-pip allocation.

#### Parameters

##### input

[`ShieldRecoveryInput`](../wiki/DotNet.Ships.Record.ShieldRecoveryInput)

The shield strength, the generator rates and the distributor figures.

##### systemsPips

`double` = `4`

The pips assigned to SYS, from zero through four.

#### Returns

[`ShieldRecoveryMetrics`](../wiki/DotNet.Ships.Record.ShieldRecoveryMetrics)

The rates, and the seconds to half and to full strength. A phase that cannot finish answers infinity.

#### Exceptions

`ArgumentNullException`

`input` is `null`.

`ArgumentOutOfRangeException`

The allocation is outside zero through four, or a figure is negative or not finite.

### SummariseCellBanks()

> `static` **SummariseCellBanks**(`banks`): [`CellBankSummary`](../wiki/DotNet.Ships.Record.CellBankSummary)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs:141](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/ShieldRecovery.cs#L141)

Aggregates fitted shield cell banks while keeping each one's power state.

#### Parameters

##### banks

`IReadOnlyList<`[`CellBankInput`](../wiki/DotNet.Ships.Record.CellBankInput)`>`

The banks, in the order their slots should be reported.

#### Returns

[`CellBankSummary`](../wiki/DotNet.Ships.Record.CellBankSummary)

The per-bank figures and the totals over the powered banks. An empty list answers an empty bank list and no totals.

#### Exceptions

`ArgumentNullException`

`banks` is `null`.
