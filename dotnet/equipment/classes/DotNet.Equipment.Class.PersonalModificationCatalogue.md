[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / PersonalModificationCatalogue

# Class: PersonalModificationCatalogue

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs#L47)

The personal-modification recipes and what each one costs.

## Remarks

A recipe is keyed by its symbol, such as `suit_increasedmeleedamage`. The symbol a journal writes is not always the recipe's own: three weapon recipes share one journal spelling across the kinetic, laser and plasma menus, and [`ModificationJournal`](../wiki/DotNet.Equipment.Class.ModificationJournal) resolves that spelling against the weapon it was read from.

The catalogues load from their shared data files on first use. Every record is immutable, so one caller cannot change another caller's answers.

## Properties

### All

> `static` **All**: `IReadOnlyDictionary<string, `[`PersonalModification`](../wiki/DotNet.Equipment.Record.PersonalModification)`>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs:58](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs#L58)

Every modification recipe, keyed by its symbol.

### AllCosts

> `static` **AllCosts**: `IReadOnlyDictionary<string, IReadOnlyList<`[`PersonalEngineeringIngredient`](../wiki/DotNet.Equipment.Record.PersonalEngineeringIngredient)`>>`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs#L61)

Every recipe's materials, keyed by the recipe's symbol.

## Methods

### Find()

> `static` **Find**(`symbol`): [`PersonalModification`](../wiki/DotNet.Equipment.Record.PersonalModification)`?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs:82](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs#L82)

Finds a modification recipe by its symbol.

#### Parameters

##### symbol

`string?`

The symbol, such as `weapon_scope`.

#### Returns

[`PersonalModification`](../wiki/DotNet.Equipment.Record.PersonalModification)`?`

The recipe, or `null` for a symbol no recipe carries.

#### Remarks

Case and surrounding whitespace are ignored. An absent symbol is a miss.

### FindCost()

> `static` **FindCost**(`symbol`): `IReadOnlyList<`[`PersonalEngineeringIngredient`](../wiki/DotNet.Equipment.Record.PersonalEngineeringIngredient)`>?`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs:92](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/47f07b921b4d2b795d17c42c6b43370f55e4a3c6/dotnet/src/EliteDangerousAlmanac/Equipment/PersonalModificationCatalogue.cs#L92)

Finds what one modification recipe costs.

#### Parameters

##### symbol

`string?`

The recipe's symbol, such as `weapon_scope`.

#### Returns

`IReadOnlyList<`[`PersonalEngineeringIngredient`](../wiki/DotNet.Equipment.Record.PersonalEngineeringIngredient)`>?`

The materials the recipe asks for, or `null` for a symbol no recipe carries.

#### Remarks

Case and surrounding whitespace are ignored. An absent symbol is a miss.
