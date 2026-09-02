[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BlueprintGrade

# Interface: BlueprintGrade

Defined in: [src/ships/engineering.ts:116](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/engineering.ts#L116)

One grade of a blueprint — the modifiers it applies to a module.

## Properties

### damageDistribution?

> `readonly` `optional` **damageDistribution?**: [`DamageDistribution`](../wiki/ships.Interface.DamageDistribution)

Defined in: [src/ships/engineering.ts:124](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/engineering.ts#L124)

Fixed damage-type split produced at this grade, when the blueprint converts a
weapon's damage. Shares are fractions (`0.155` = 15.5%); absent types deal no
damage after conversion.

***

### features

> `readonly` **features**: readonly [`BlueprintFeature`](../wiki/ships.Interface.BlueprintFeature)[]

Defined in: [src/ships/engineering.ts:118](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/ships/engineering.ts#L118)

The stat modifiers this grade applies (feed to [computeModifiers](../wiki/ships.Function.computeModifiers)).
