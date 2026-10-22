[EliteDangerousAlmanac](../wiki/DotNet.API) / [Equipment](../wiki/DotNet.Equipment) / ModificationJournal

# Class: ModificationJournal

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/ModificationJournal.cs:15](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/dotnet/src/EliteDangerousAlmanac/Equipment/ModificationJournal.cs#L15)

Resolves the modification symbol a journal writes onto its own recipe.

## Remarks

The journal leaves the technology off Greater Range, Headshot Damage and Higher Accuracy: it writes `weapon_range` for the kinetic, laser and plasma recipes alike. Those recipes ask for different materials, so the weapon the symbol was read from is what settles which one the journal means. Its engineering type picks the recipe out of the group. This is the same collision the ship engineering resolver answers.

## Methods

### ResolveForWeapon()

> `static` **ResolveForWeapon**(`weaponSymbol`, `journalSymbol`): `string`

Defined in: [dotnet/src/EliteDangerousAlmanac/Equipment/ModificationJournal.cs:29](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/38fef6602abe7d56745b1f9ad33ab5d880dc5241/dotnet/src/EliteDangerousAlmanac/Equipment/ModificationJournal.cs#L29)

Resolves one journal modification symbol against the weapon that carries it.

#### Parameters

##### weaponSymbol

`string?`

The weapon's item symbol.

##### journalSymbol

`string`

The modification symbol as the journal writes it.

#### Returns

`string`

The recipe symbol the catalogue is keyed by, or the journal symbol unchanged where no weapon carries the symbol, or the journal spelling names one recipe already.

#### Exceptions

`ArgumentNullException`

The journal symbol is absent.
