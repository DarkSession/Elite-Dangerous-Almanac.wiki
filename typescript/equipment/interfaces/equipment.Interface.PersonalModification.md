[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalModification

# Interface: PersonalModification

Defined in: [src/equipment/modifications.ts:31](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/equipment/modifications.ts#L31)

One permanent personal-equipment engineering recipe.

## Properties

### engineers

> `readonly` **engineers**: readonly `string`[]

Defined in: [src/equipment/modifications.ts:37](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/equipment/modifications.ts#L37)

English names of the on-foot engineers who offer the modification.

***

### modifiers

> `readonly` **modifiers**: readonly [`PersonalModifier`](../wiki/equipment.Interface.PersonalModifier)[]

Defined in: [src/equipment/modifications.ts:60](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/equipment/modifications.ts#L60)

The stat multipliers the modification applies, in the order the game applies
them. Fold one onto a base value with `applyPersonalModifiers` from
`equipment/engineering`.

A modifier names a stat of whatever it modifies, which is usually the equipment
the recipe is installed on. Two suit modifications move something else, and a
consumer has to know about both: Extra Ammo Capacity multiplies a *weapon's*
`reserveAmmo`, and Reduced Tool Battery Consumption halves a *tool's*
`powerUsage` and the Energylink's `overloadPowerUsage` under the name
`toolEnergyDrain`.

#### Remarks

**Empty** where the recipe changes nothing this catalogue names. Night Vision,
Scope, Reload Speed, Stowed reloading and Combat Movement Speed have no numeric
magnitude at all — Scope swaps the sight, and each weapon's two magnifications
are on its own `scopeMagnification`; Reload Speed shortens the reload, and each
weapon's two reload times are on its own `reloadTime`. Faster Handling, Improved
Hip Fire Accuracy, Stability and Improved Jump Assist do change stats, ones the
personal stats panel does not put a number on; see
[`data/equipment/SOURCES.md`](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/main/data/equipment/SOURCES.md).

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/modifications.ts:33](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/equipment/modifications.ts#L33)

English in-game display name.

***

### target

> `readonly` **target**: [`PersonalModificationTarget`](../wiki/equipment.TypeAlias.PersonalModificationTarget)

Defined in: [src/equipment/modifications.ts:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/71e574f8029435b3a7a5de938e2de1991ad1905e/typescript/src/equipment/modifications.ts#L35)

Whether the modification fits suits or handheld weapons.
