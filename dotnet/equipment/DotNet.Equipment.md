[EliteDangerousAlmanac](../wiki/DotNet.API) / Equipment

# Equipment

On-foot equipment: the suits, the handheld weapons and the tools an Odyssey commander
carries, with what upgrading and engineering one costs.

[SuitCatalogue](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Class.SuitCatalogue),
[PersonalWeaponCatalogue](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Class.PersonalWeaponCatalogue)
and
[PersonalToolCatalogue](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Class.PersonalToolCatalogue)
are the three catalogues; each takes a name or a symbol in any casing and answers `null`
for a miss.

A grade is a separate record from the item, because a suit's figures change with it:
[SuitGrade](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Record.SuitGrade)
and
[PersonalWeaponGrade](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Record.PersonalWeaponGrade).
[PersonalUpgradeCosts](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Class.PersonalUpgradeCosts)
prices a step up that ladder,
[PersonalModificationCatalogue](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Class.PersonalModificationCatalogue)
holds the engineering recipes and what each one costs, and
[PersonalEngineering](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Class.PersonalEngineering)
does the arithmetic a modification applies.

[SuitLoadout.Parse](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Record.SuitLoadout)
reads a journal `SuitLoadout` event into a
[SuitLoadout](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/wiki/DotNet.Equipment.Record.SuitLoadout),
so what a commander is actually wearing reads back with the same records the catalogues
answer with, and states what it could not fit rather than dropping it.

## Classes

- [EquipmentGrades](../wiki/DotNet.Equipment.Class.EquipmentGrades)
- [ModificationJournal](../wiki/DotNet.Equipment.Class.ModificationJournal)
- [PersonalEngineering](../wiki/DotNet.Equipment.Class.PersonalEngineering)
- [PersonalModificationCatalogue](../wiki/DotNet.Equipment.Class.PersonalModificationCatalogue)
- [PersonalToolCatalogue](../wiki/DotNet.Equipment.Class.PersonalToolCatalogue)
- [PersonalUpgradeCosts](../wiki/DotNet.Equipment.Class.PersonalUpgradeCosts)
- [PersonalWeaponCatalogue](../wiki/DotNet.Equipment.Class.PersonalWeaponCatalogue)
- [SuitCatalogue](../wiki/DotNet.Equipment.Class.SuitCatalogue)

## Records

- [FittedPersonalModification](../wiki/DotNet.Equipment.Record.FittedPersonalModification)
- [FittedPersonalWeapon](../wiki/DotNet.Equipment.Record.FittedPersonalWeapon)
- [PersonalEngineeringIngredient](../wiki/DotNet.Equipment.Record.PersonalEngineeringIngredient)
- [PersonalModification](../wiki/DotNet.Equipment.Record.PersonalModification)
- [PersonalModifier](../wiki/DotNet.Equipment.Record.PersonalModifier)
- [PersonalMount](../wiki/DotNet.Equipment.Record.PersonalMount)
- [PersonalTool](../wiki/DotNet.Equipment.Record.PersonalTool)
- [PersonalWeapon](../wiki/DotNet.Equipment.Record.PersonalWeapon)
- [PersonalWeaponGrade](../wiki/DotNet.Equipment.Record.PersonalWeaponGrade)
- [PersonalWeaponMetrics](../wiki/DotNet.Equipment.Record.PersonalWeaponMetrics)
- [ReloadTime](../wiki/DotNet.Equipment.Record.ReloadTime)
- [ScopeMagnification](../wiki/DotNet.Equipment.Record.ScopeMagnification)
- [Suit](../wiki/DotNet.Equipment.Record.Suit)
- [SuitGrade](../wiki/DotNet.Equipment.Record.SuitGrade)
- [SuitIdentity](../wiki/DotNet.Equipment.Record.SuitIdentity)
- [SuitLoadout](../wiki/DotNet.Equipment.Record.SuitLoadout)
- [SuitLoadoutEvent](../wiki/DotNet.Equipment.Record.SuitLoadoutEvent)
- [SuitLoadoutImportOutcome](../wiki/DotNet.Equipment.Record.SuitLoadoutImportOutcome)
- [SuitLoadoutModuleEvent](../wiki/DotNet.Equipment.Record.SuitLoadoutModuleEvent)

## Enumerations

- [PersonalDamageType](../wiki/DotNet.Equipment.Enumeration.PersonalDamageType)
- [PersonalFireMode](../wiki/DotNet.Equipment.Enumeration.PersonalFireMode)
- [PersonalModificationTarget](../wiki/DotNet.Equipment.Enumeration.PersonalModificationTarget)
- [PersonalWeaponClass](../wiki/DotNet.Equipment.Enumeration.PersonalWeaponClass)
- [PersonalWeaponEngineeringType](../wiki/DotNet.Equipment.Enumeration.PersonalWeaponEngineeringType)
- [PersonalWeaponSlot](../wiki/DotNet.Equipment.Enumeration.PersonalWeaponSlot)
- [SuitLoadoutImportAction](../wiki/DotNet.Equipment.Enumeration.SuitLoadoutImportAction)
- [WeaponUpgradeGroup](../wiki/DotNet.Equipment.Enumeration.WeaponUpgradeGroup)
