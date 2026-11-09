[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleLimits

# Class: ModuleLimits

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs#L47)

The per-ship module-count limits.

## Remarks

The base allowances and the fitted increases reproduce EDSY's own model. See `ATTRIBUTIONS.md` for credit and licence terms.

## Properties

### ShipLimits

> `static` **ShipLimits**: `IReadOnlyDictionary<`[`ModuleLimitGroup`](../wiki/DotNet.Ships.Enumeration.ModuleLimitGroup)`, int>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs#L60)

The modules allowed in each per-ship limit family, before any fitted increase.

#### Remarks

Every figure is a whole-module count above zero. A fitted increase raises this base, so read [`Calculate`](../wiki/DotNet.Ships.Class.ModuleLimits#calculate) for the effective allowance rather than adding grants by hand.

## Methods

### Calculate()

> `static` **Calculate**(`modules`): `IReadOnlyList<`[`ModuleLimitUsage`](../wiki/DotNet.Ships.Record.ModuleLimitUsage)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs:69](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/42e874ed8f8b2ad89f99b9a21cc575851415f646/dotnet/src/EliteDangerousAlmanac/Ships/ModuleLimits.cs#L69)

Resolves every per-ship allowance for one fitted module list.

#### Parameters

##### modules

`IReadOnlyList<`[`ModuleLimitEntry`](../wiki/DotNet.Ships.Record.ModuleLimitEntry)`>`

The fitted modules reduced to their limit facts. Every entry carrying a limit group consumes one place, and every increase raises the family it names.

#### Returns

`IReadOnlyList<`[`ModuleLimitUsage`](../wiki/DotNet.Ships.Record.ModuleLimitUsage)`>`

One usage record for every known family, in the order the base limits state them.

#### Exceptions

`ArgumentNullException`

`modules` is `null`.
