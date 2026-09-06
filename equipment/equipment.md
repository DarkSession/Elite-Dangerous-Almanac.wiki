[@elite-dangerous-almanac/core](../wiki/modules) / equipment

# equipment

Elite Dangerous personal equipment: Odyssey suits, handheld weapons, suit tools,
Pioneer Supplies grade progression and engineer-applied modifications.

**Reading a journal suit loadout? Start with [parseSuitLoadout](../wiki/equipment.Function.parseSuitLoadout).** It takes a
`SuitLoadout`, `SwitchSuitLoadout` or `CreateSuitLoadout` event and answers with the
suit, its stats at the grade it states, its modifications and the weapon at each
mount. The lookups below are what it resolves an event against, and what an outfitting
screen browsing the catalogues calls directly.

Material shopping lists are deliberately leaf-only: import grade-upgrade costs from
`equipment/upgrade-costs` and modification costs from
`equipment/modification-costs`. Keeping them off this barrel lets identity and stat
lookups avoid bundling recipe ingredients.

## Interfaces

- [FittedPersonalModification](../wiki/equipment.Interface.FittedPersonalModification)
- [FittedPersonalWeapon](../wiki/equipment.Interface.FittedPersonalWeapon)
- [PersonalEngineeringIngredient](../wiki/equipment.Interface.PersonalEngineeringIngredient)
- [PersonalModification](../wiki/equipment.Interface.PersonalModification)
- [PersonalModifier](../wiki/equipment.Interface.PersonalModifier)
- [PersonalMount](../wiki/equipment.Interface.PersonalMount)
- [PersonalTool](../wiki/equipment.Interface.PersonalTool)
- [PersonalWeapon](../wiki/equipment.Interface.PersonalWeapon)
- [PersonalWeaponGrade](../wiki/equipment.Interface.PersonalWeaponGrade)
- [PersonalWeaponMetrics](../wiki/equipment.Interface.PersonalWeaponMetrics)
- [ReloadTime](../wiki/equipment.Interface.ReloadTime)
- [ScopeMagnification](../wiki/equipment.Interface.ScopeMagnification)
- [Suit](../wiki/equipment.Interface.Suit)
- [SuitGrade](../wiki/equipment.Interface.SuitGrade)
- [SuitLoadout](../wiki/equipment.Interface.SuitLoadout)
- [SuitLoadoutEvent](../wiki/equipment.Interface.SuitLoadoutEvent)
- [SuitLoadoutImportOutcome](../wiki/equipment.Interface.SuitLoadoutImportOutcome)
- [SuitLoadoutModuleEvent](../wiki/equipment.Interface.SuitLoadoutModuleEvent)

## Type Aliases

- [EquipmentGrade](../wiki/equipment.TypeAlias.EquipmentGrade)
- [PersonalDamageType](../wiki/equipment.TypeAlias.PersonalDamageType)
- [PersonalFireMode](../wiki/equipment.TypeAlias.PersonalFireMode)
- [PersonalModificationTarget](../wiki/equipment.TypeAlias.PersonalModificationTarget)
- [PersonalMountKey](../wiki/equipment.TypeAlias.PersonalMountKey)
- [PersonalWeaponClass](../wiki/equipment.TypeAlias.PersonalWeaponClass)
- [PersonalWeaponEngineeringType](../wiki/equipment.TypeAlias.PersonalWeaponEngineeringType)
- [PersonalWeaponSlot](../wiki/equipment.TypeAlias.PersonalWeaponSlot)
- [WeaponUpgradeGroup](../wiki/equipment.TypeAlias.WeaponUpgradeGroup)

## Variables

- [PERSONAL\_MODIFICATIONS](../wiki/equipment.Variable.PERSONAL_MODIFICATIONS)
- [PERSONAL\_TOOLS](../wiki/equipment.Variable.PERSONAL_TOOLS)
- [PERSONAL\_WEAPONS](../wiki/equipment.Variable.PERSONAL_WEAPONS)
- [SUITS](../wiki/equipment.Variable.SUITS)

## Functions

- [applyPersonalModifiers](../wiki/equipment.Function.applyPersonalModifiers)
- [getPersonalModification](../wiki/equipment.Function.getPersonalModification)
- [getPersonalToolById](../wiki/equipment.Function.getPersonalToolById)
- [getPersonalWeaponByName](../wiki/equipment.Function.getPersonalWeaponByName)
- [getPersonalWeaponBySymbol](../wiki/equipment.Function.getPersonalWeaponBySymbol)
- [getPersonalWeaponGrade](../wiki/equipment.Function.getPersonalWeaponGrade)
- [getSuitByFamily](../wiki/equipment.Function.getSuitByFamily)
- [getSuitByName](../wiki/equipment.Function.getSuitByName)
- [getSuitBySymbol](../wiki/equipment.Function.getSuitBySymbol)
- [getSuitGrade](../wiki/equipment.Function.getSuitGrade)
- [parseSuitLoadout](../wiki/equipment.Function.parseSuitLoadout)
- [personalWeaponMetrics](../wiki/equipment.Function.personalWeaponMetrics)
- [resolvePersonalModificationForWeapon](../wiki/equipment.Function.resolvePersonalModificationForWeapon)
- [sumPersonalEngineeringIngredients](../wiki/equipment.Function.sumPersonalEngineeringIngredients)
