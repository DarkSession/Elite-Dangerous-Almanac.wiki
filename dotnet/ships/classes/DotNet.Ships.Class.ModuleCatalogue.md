[EliteDangerousAlmanac](../wiki/DotNet.API) / [Ships](../wiki/DotNet.Ships) / ModuleCatalogue

# Class: ModuleCatalogue

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:25](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L25)

The outfitting registry — every fittable module, split by Frontier's four categories, with the lookups that turn a journal item string into a record.

## Remarks

Every lookup searches [`All`](../wiki/DotNet.Ships.Class.ModuleCatalogue#all) by default. A journal item string does not say which category it belongs to, so a caller needs no category to find one, and a symbol is unique across all four.

The four category catalogues are for listing a category — an outfitting screen's hardpoint tab. They make poor narrowing arguments: no symbol and no display name is shared across categories, so passing one to a lookup can only make it miss.

## Properties

### All

> `static` **All**: `IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:63](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L63)

Every outfitting module: core, then internal, then hardpoint, then utility, each in Frontier's registry order.

### Core

> `static` **Core**: `IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:48](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L48)

Every core internal module — the eight mounts every hull must fill — in Frontier's registry order. The armour variants here are the one ship-specific module.

### Hardpoint

> `static` **Hardpoint**: `IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:54](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L54)

Every hardpoint weapon and tool, in Frontier's registry order.

### Internal

> `static` **Internal**: `IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L51)

Every optional internal module, in Frontier's registry order.

### Utility

> `static` **Utility**: `IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L57)

Every utility-mount fitting, in Frontier's registry order.

## Methods

### BulkheadsForShip()

> `static` **BulkheadsForShip**(`ship`, `modules?`): `IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:116](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L116)

Every bulkhead a hull can be fitted with, in catalogue order.

#### Parameters

##### ship

`string?`

The hull's display name as the registry spells it, such as `Anaconda`. Leading and trailing whitespace and case are ignored; matching is otherwise exact.

##### modules

`IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>?` = `null`

The subset to search. Bulkheads live in the core catalogue, so narrowing to any other category answers an empty list.

#### Returns

`IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

The hull's bulkheads — five variants, or six on a hull whose stock alloy has its own `_Grade1_Default` record (the Caspian Explorer, the Anaconda Mk II) — or an empty list when none are carried for that hull.

#### Remarks

Bulkheads are the only hull-specific module; everything else fits by slot size, so this does not answer "what else can this hull carry" — that is the hull's slot layout.

### FindByName()

> `static` **FindByName**(`name`, `modules?`): `IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:93](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L93)

Every module with one display name, in catalogue order.

#### Parameters

##### name

`string?`

The display name as the registry spells it, such as `Pulse Laser`. Leading and trailing whitespace and case are ignored; matching is otherwise exact.

##### modules

`IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>?` = `null`

The subset to search. Omit it to search every module.

#### Returns

`IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

The matches, in catalogue order.

#### Remarks

A display name is shared across sizes, ratings and, for armour, hulls, so this answers a list. Use the symbol as the key when you want exactly one module.

### FindBySymbol()

> `static` **FindBySymbol**(`symbol`, `modules?`): [`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:75](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L75)

Finds a module by its internal symbol.

#### Parameters

##### symbol

`string?`

The internal identifier, such as `Hpt_PulseLaser_Fixed_Small`. Leading and trailing whitespace and case are ignored, so the journal's lower-cased form resolves too.

##### modules

`IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>?` = `null`

The subset to search. Omit it to search every module, which is also the only indexed path.

#### Returns

[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`?`

The module, or `null` when no module has that symbol.

### InCategory()

> `static` **InCategory**(`category`): `IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs:124](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/dotnet/src/EliteDangerousAlmanac/Ships/ModuleCatalogue.cs#L124)

Every module in one outfitting category, in registry order.

#### Parameters

##### category

[`ModuleCategory`](../wiki/DotNet.Ships.Enumeration.ModuleCategory)

The category to list.

#### Returns

`IReadOnlyList<`[`OutfittingModule`](../wiki/DotNet.Ships.Record.OutfittingModule)`>`

The category's own catalogue.
