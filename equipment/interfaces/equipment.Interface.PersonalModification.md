[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalModification

# Interface: PersonalModification

Defined in: [src/equipment/modifications.ts:25](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/47ba8f92118aec3279675afb875bec1115bd53ca/typescript/src/equipment/modifications.ts#L25)

One permanent personal-equipment engineering recipe.

## Properties

### engineers

> `readonly` **engineers**: readonly `string`[]

Defined in: [src/equipment/modifications.ts:31](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/47ba8f92118aec3279675afb875bec1115bd53ca/typescript/src/equipment/modifications.ts#L31)

English names of the on-foot engineers who offer the modification.

***

### modifiers

> `readonly` **modifiers**: readonly [`PersonalModifier`](../wiki/equipment.Interface.PersonalModifier)[]

Defined in: [src/equipment/modifications.ts:52](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/47ba8f92118aec3279675afb875bec1115bd53ca/typescript/src/equipment/modifications.ts#L52)

The stat multipliers the modification applies, in the order the game applies
them. Fold one onto a base value with `applyPersonalModifiers` from
`equipment/engineering`.

A modifier names a stat of whatever it modifies, which is usually the equipment
the recipe is installed on. Extra Ammo Capacity is the exception a consumer has
to know about: it is a suit modification and it multiplies a *weapon's*
`reserveAmmo`.

#### Remarks

**Empty** where the recipe changes nothing this catalogue names. Night Vision,
Scope, Reload Speed, Stowed reloading and Combat Movement Speed have no numeric
magnitude at all — Scope swaps the sight, and each weapon's two magnifications
are on its own `scopeMagnification`; Reload Speed shortens the reload, and each
weapon's two reload times are on its own `reloadTime`. Faster Handling, Improved
Hip Fire Accuracy, Stability and Improved Jump Assist do change stats, ones the
personal stats panel does not put a number on; see
[`data/equipment/SOURCES.md`](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/main/data/equipment/SOURCES.md).

***

### name

> `readonly` **name**: `string`

Defined in: [src/equipment/modifications.ts:27](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/47ba8f92118aec3279675afb875bec1115bd53ca/typescript/src/equipment/modifications.ts#L27)

English in-game display name.

***

### target

> `readonly` **target**: [`PersonalModificationTarget`](../wiki/equipment.TypeAlias.PersonalModificationTarget)

Defined in: [src/equipment/modifications.ts:29](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/47ba8f92118aec3279675afb875bec1115bd53ca/typescript/src/equipment/modifications.ts#L29)

Whether the modification fits suits or handheld weapons.
