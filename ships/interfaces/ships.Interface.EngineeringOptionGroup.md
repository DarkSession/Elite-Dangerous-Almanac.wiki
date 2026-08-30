[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / EngineeringOptionGroup

# Interface: EngineeringOptionGroup

Defined in: [src/ships/engineering-options.ts:146](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/ships/engineering-options.ts#L146)

What one group of modules can be engineered with.

## Remarks

A group carries no display name, because the game has no engineering-group label to
carry: an engineering menu is headed by the module's own outfitting family. Name a
group by naming that family — `getOutfittingFamilyName(module.familyId, locale)` in
`i18n/module-families`.

## Properties

### blueprints

> `readonly` **blueprints**: readonly `string`[]

Defined in: [src/ships/engineering-options.ts:148](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/ships/engineering-options.ts#L148)

Blueprint ids the group accepts. Join to `BLUEPRINTS`.

***

### experimentals

> `readonly` **experimentals**: readonly `string`[]

Defined in: [src/ships/engineering-options.ts:150](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/ships/engineering-options.ts#L150)

Experimental-effect ids the group accepts. Join to `EXPERIMENTAL_EFFECTS`.
