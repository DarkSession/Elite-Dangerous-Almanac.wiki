[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ExperimentalEffectCatalogue

# Class: ExperimentalEffectCatalogue

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ExperimentalEffectCatalogue.cs:17](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ExperimentalEffectCatalogue.cs#L17)

The experimental-effect mechanics catalogue: each special effect's stat modifiers and behaviour, keyed by the effect's Frontier symbol as a journal loadout event carries it.

## Remarks

Material shopping lists live in [`ExperimentalEffectCosts`](../wiki/DotNet.Ships.Class.ExperimentalEffectCosts), so applying an effect does not load what it costs. Data comes from EDSY, which is the registry carrying the numeric experimental modifiers; see `data/ships/SOURCES.md` for provenance.

## Properties

### All

> `static` **All**: `IReadOnlyDictionary<string, `[`ExperimentalEffect`](../wiki/DotNet.Ships.Record.ExperimentalEffect)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ExperimentalEffectCatalogue.cs:22](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ExperimentalEffectCatalogue.cs#L22)

Every experimental effect, keyed by Frontier symbol. Lookups ignore case.

## Methods

### Find()

> `static` **Find**(`experimentalEffectSymbol`): [`ExperimentalEffect`](../wiki/DotNet.Ships.Record.ExperimentalEffect)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ExperimentalEffectCatalogue.cs:30](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f4a87d7bfc4c4be81951138f6fb1d37720d1ff5d/dotnet/src/EliteDangerousAlmanac/Ships/ExperimentalEffectCatalogue.cs#L30)

Finds an experimental effect by its Frontier symbol.

#### Parameters

##### experimentalEffectSymbol

`string?`

The effect identifier, such as `special_fsd_heavy`. Leading and trailing whitespace and case are ignored.

#### Returns

[`ExperimentalEffect`](../wiki/DotNet.Ships.Record.ExperimentalEffect)`?`

The effect, or `null` when the identifier is unknown.
