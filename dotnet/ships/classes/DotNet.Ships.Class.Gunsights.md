[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / Gunsights

# Class: Gunsights

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Gunsights.cs:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/Gunsights.cs#L36)

The fixed-weapon frontal gunsights for every player-flyable ship.

## Remarks

The catalogue keeps only the geometry needed to place each hardpoint at any target range: a horizontal and a vertical offset from the cockpit, both in metres.

A hull's offsets follow its own hardpoints in exactly the same order, which is why this compact catalogue does not repeat the slot names. Pair an offset with the hardpoint at the same position. The number in a journal slot key is not that position: some hulls skip or reorder those numbers, so resolve a journal key through the hull's enumerated slots first.

The offsets are observed in-game. See `data/ships/SOURCES.md`.

## Properties

### All

> `static` **All**: `IReadOnlyDictionary<string, IReadOnlyList<`[`GunsightOffset`](../wiki/DotNet.Ships.Record.GunsightOffset)`>>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Gunsights.cs:46](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/Gunsights.cs#L46)

Every hull's fixed-weapon offsets, keyed by hull symbol.

#### Remarks

It covers every hardpoint of every player-flyable hull. The map and its lists refuse mutation.

## Methods

### Find()

> `static` **Find**(`shipSymbol`): `IReadOnlyList<`[`GunsightOffset`](../wiki/DotNet.Ships.Record.GunsightOffset)`>?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Gunsights.cs:53](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/Gunsights.cs#L53)

Looks up a hull's gunsight by its internal symbol, ignoring case.

#### Parameters

##### shipSymbol

`string?`

The hull symbol. Leading and trailing whitespace and letter case are ignored.

#### Returns

`IReadOnlyList<`[`GunsightOffset`](../wiki/DotNet.Ships.Record.GunsightOffset)`>?`

The hull's offsets, or `null` where the hull is unknown.

### Project()

> `static` **Project**(`gunsight`, `targetRangeMetres`): `IReadOnlyList<`[`GunsightPoint`](../wiki/DotNet.Ships.Record.GunsightPoint)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/Gunsights.cs:72](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/1d7bb3a69cd28e49152af4128490b58807c9bdc1/dotnet/src/EliteDangerousAlmanac/Ships/Gunsights.cs#L72)

Projects a gunsight onto a target plane at a chosen range.

#### Parameters

##### gunsight

`IReadOnlyList<`[`GunsightOffset`](../wiki/DotNet.Ships.Record.GunsightOffset)`>`

The camera-relative hardpoint offsets, in metres.

##### targetRangeMetres

`double`

The target-plane distance, in metres, which must be above zero.

#### Returns

`IReadOnlyList<`[`GunsightPoint`](../wiki/DotNet.Ships.Record.GunsightPoint)`>`

One angular-tangent point per offset, in the order the offsets came. To place a point on a perspective display, divide each tangent by the tangent of the corresponding half field of view, and invert the vertical result where screen coordinates increase downwards.

#### Remarks

This is fixed, ship-forward geometry. It does not model gimbal or turret tracking, projectile travel, target motion, or head-look.

#### Exceptions

`ArgumentNullException`

`gunsight` is `null`.

`ArgumentOutOfRangeException`

The target range is not a finite number above zero.
