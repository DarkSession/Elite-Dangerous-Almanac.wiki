[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringOptionGroup

# Interface: EngineeringOptionGroup

Defined in: [src/ships/engineering-options.ts:143](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/typescript/src/ships/engineering-options.ts#L143)

What one group of modules can be engineered with.

## Remarks

A group carries no display name, because the game has no engineering-group label to
carry: an engineering menu is headed by the module's own outfitting family. Name a
group by naming that family — `getOutfittingFamilyName(module.familyId, locale)` in
`i18n/module-families`.

## Properties

### blueprints

> `readonly` **blueprints**: readonly `string`[]

Defined in: [src/ships/engineering-options.ts:145](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/typescript/src/ships/engineering-options.ts#L145)

Blueprint ids the group accepts. Join to `BLUEPRINTS`.

***

### experimentals

> `readonly` **experimentals**: readonly `string`[]

Defined in: [src/ships/engineering-options.ts:147](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/0cb30388979723d5ff34b5c3d9d09b797ee6423e/typescript/src/ships/engineering-options.ts#L147)

Experimental-effect ids the group accepts. Join to `EXPERIMENTAL_EFFECTS`.
