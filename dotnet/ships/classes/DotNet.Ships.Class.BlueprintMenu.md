[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / BlueprintMenu

# Class: BlueprintMenu

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BlueprintMenu.cs:9](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/dotnet/src/EliteDangerousAlmanac/Ships/BlueprintMenu.cs#L9)

Finds the entry a module's engineering menu lists for a fitted blueprint.

## Methods

### FindForModule()

> `static` **FindForModule**(`moduleSymbol`, `blueprintSymbol`): `string?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/BlueprintMenu.cs:70](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/dotnet/src/EliteDangerousAlmanac/Ships/BlueprintMenu.cs#L70)

The identifier a module's ordinary engineering menu lists for the recipe a fitted `BlueprintName` names.

#### Parameters

##### moduleSymbol

`string?`

A module symbol, such as `Int_LifeSupport_Size4_Class2`. Leading and trailing whitespace and case are ignored. An unknown or absent module offers no menu.

##### blueprintSymbol

`string?`

A catalogue or journal blueprint identifier, such as `Misc_LightWeight`, matched case-insensitively after trimming.

#### Returns

`string?`

The menu's identifier in the catalogue's own spelling, which is one entry of [`EngineeringOptions.BlueprintsFor`](../wiki/DotNet.Ships.Class.EngineeringOptions#blueprintsfor) and finds a recipe in [`BlueprintCatalogue`](../wiki/DotNet.Ships.Class.BlueprintCatalogue); or `null` when the menu lists no entry for this recipe, or when either argument is `null`.

#### Remarks

A fitted module and its menu can spell one recipe two ways, so comparing the two identifiers as written misses a match. This settles both cases where that happens. The first is a journal collision: the game writes `Sensor_LongRange` on a wake scanner, and the scanner menu lists `Scanner_LongRange`. [`BlueprintJournal`](../wiki/DotNet.Ships.Class.BlueprintJournal) reads that identifier against the module first. The second is a generic spelling: where a modification applies to several module families, the menu lists the family's own identifier and a build authored elsewhere can carry the generic `Misc_*` identifier. A life support's Lightweight is `LifeSupport_LightWeight` in the menu and `Misc_LightWeight` in an EDSY-authored build. A generic identifier matches the menu entry that is not itself generic and has the same name, grades and modified stats.

The match ignores magnitudes on purpose. The shielded life-support recipe draws twelve percent more power at grade five than the generic one, and the two are still one menu entry. So use the returned identifier to find the menu entry, and keep the fitted identifier for the numbers: a build's engineering already rolls under the recipe it names.

A generic identifier never matches another generic identifier, and never matches a family recipe that changes different stats. `Misc_LightWeight` on a pulse laser finds nothing, because a weapon's Lightweight also cuts distributor draw. `Misc_ChaffCapacity` on a heat sink launcher finds nothing: that menu lists `Misc_HeatSinkCapacity`, which is generic too, and the two roll different ammunition.

Only the ordinary menu of [`EngineeringOptions`](../wiki/DotNet.Ships.Class.EngineeringOptions) is read. A Mercenary recipe sold with a module is not on that menu, so this finds nothing for it; it is the same identifier in [`ShipLoadout.AvailableBlueprints`](../wiki/DotNet.Ships.Class.ShipLoadout#availableblueprints) and needs no matching.

#### Example

```csharp
string? lightweight = BlueprintMenu.FindForModule("Int_LifeSupport_Size4_Class2", "Misc_LightWeight"); // "LifeSupport_LightWeight"
string? longRange = BlueprintMenu.FindForModule("Hpt_CloudScanner_Size0_Class5", "Sensor_LongRange"); // "Scanner_LongRange"
string? none = BlueprintMenu.FindForModule("Hpt_PulseLaser_Fixed_Small", "Misc_LightWeight"); // null
```
