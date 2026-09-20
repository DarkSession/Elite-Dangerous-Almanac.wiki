[EliteDangerousAlmanac](../wiki/DotNet.API) / [GalaxyMap](../wiki/DotNet.GalaxyMap) / GalaxyMapMarkerCatalogue

# Class: GalaxyMapMarkerCatalogue

Defined in: [dotnet/src/EliteDangerousAlmanac/GalaxyMap/GalaxyMapMarkerCatalogue.cs:35](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/dotnet/src/EliteDangerousAlmanac/GalaxyMap/GalaxyMapMarkerCatalogue.cs#L35)

The galaxy map's location markers and the lookups that search them.

## Remarks

The galaxy map draws an icon over a system to say what is there: a bookmark, a community goal, a conflict zone, a damaged station. Each marker has a colour the game is consistent about, and this catalogue reports it.

A marker's [`GalaxyMapMarker.Symbol`](../wiki/DotNet.GalaxyMap.Record.GalaxyMapMarker#symbol-1) also names its vector asset under `assets/galaxy-map/`, whose root `<svg>` carries the same colour. The assets are shared repository files rather than package content.

The colours are read from the in-game galaxy map. See `data/galaxy-map/SOURCES.md` for provenance and `ATTRIBUTIONS.md` for credit.

## Example

```csharp
using EliteDangerousAlmanac.GalaxyMap;

string? color = GalaxyMapMarkerCatalogue.FindColor("conflict-zone");
GalaxyMapMarker? marker = GalaxyMapMarkerCatalogue.FindBySymbol("front-line");
string frame = marker!.FrameColor;
```

## Properties

### All

> `static` **All**: `IReadOnlyList<`[`GalaxyMapMarker`](../wiki/DotNet.GalaxyMap.Record.GalaxyMapMarker)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/GalaxyMap/GalaxyMapMarkerCatalogue.cs:44](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/dotnet/src/EliteDangerousAlmanac/GalaxyMap/GalaxyMapMarkerCatalogue.cs#L44)

Every galaxy-map marker, sorted by [`GalaxyMapMarker.Symbol`](../wiki/DotNet.GalaxyMap.Record.GalaxyMapMarker#symbol-1).

## Methods

### FindBySymbol()

> `static` **FindBySymbol**(`symbol`): [`GalaxyMapMarker`](../wiki/DotNet.GalaxyMap.Record.GalaxyMapMarker)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/GalaxyMap/GalaxyMapMarkerCatalogue.cs:52](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/dotnet/src/EliteDangerousAlmanac/GalaxyMap/GalaxyMapMarkerCatalogue.cs#L52)

Finds a marker by its symbol.

#### Parameters

##### symbol

`string?`

The marker symbol, such as `station-under-attack`. Leading and trailing whitespace and case are ignored.

#### Returns

[`GalaxyMapMarker`](../wiki/DotNet.GalaxyMap.Record.GalaxyMapMarker)`?`

The marker, or `null` when none has that symbol.

### FindColor()

> `static` **FindColor**(`symbol`): `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/GalaxyMap/GalaxyMapMarkerCatalogue.cs:63](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/32a8a5ef8b5c10b65f8e9e188df5ab695c614d8b/dotnet/src/EliteDangerousAlmanac/GalaxyMap/GalaxyMapMarkerCatalogue.cs#L63)

Finds the colour a marker's glyph is drawn in.

#### Parameters

##### symbol

`string?`

The marker symbol, such as `titan`. Leading and trailing whitespace and case are ignored.

#### Returns

`string?`

The `#RRGGBB` colour, or `null` when no marker has that symbol.
