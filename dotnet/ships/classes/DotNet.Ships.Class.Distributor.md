[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / Distributor

# Class: Distributor

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs#L72)

The power distributor's capacitor capacities and pip-scaled recharge rates.

## Remarks

A distributor's catalogue recharge figures are its four-pip maxima. SYS, ENG and WEP all use the same non-linear allocation curve.

The SYS and WEP curves follow EDCD/Coriolis. The ENG curve is cross-checked against EDSY's boost-frequency calculation. See `ATTRIBUTIONS.md` for credit and licence terms.

## Methods

### Metrics()

> `static` **Metrics**(`input`): [`DistributorMetrics`](../wiki/DotNet.Ships.Record.DistributorMetrics)

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs:91](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/Distributor.cs#L91)

Calculates the SYS, ENG and WEP recharge at one set of pip allocations.

#### Parameters

##### input

[`DistributorInput`](../wiki/DotNet.Ships.Record.DistributorInput)

All three capacities, their rated four-pip recharge rates and the pips to model.

#### Returns

[`DistributorMetrics`](../wiki/DotNet.Ships.Record.DistributorMetrics)

The capacity, the rated recharge and the actual recharge for each capacitor, and the allocations used.

#### Remarks

Each allocation defaults independently to four. The allocations do not have to sum to the six pips the game offers, so a caller can compare independent scenarios in one result.

#### Exceptions

`ArgumentNullException`

`input` is `null`.

`ArgumentOutOfRangeException`

A capacity or recharge rate is negative or not finite, or a pip allocation is outside zero through four.
