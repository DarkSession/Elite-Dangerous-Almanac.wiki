[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BlueprintGrade

# Interface: BlueprintGrade

Defined in: [src/ships/engineering.ts:115](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/engineering.ts#L115)

One grade of a blueprint — the modifiers it applies to a module.

## Properties

### damageDistribution?

> `readonly` `optional` **damageDistribution?**: [`DamageDistribution`](../wiki/ships.Interface.DamageDistribution)

Defined in: [src/ships/engineering.ts:123](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/engineering.ts#L123)

Fixed damage-type split produced at this grade, when the blueprint converts a
weapon's damage. Shares are fractions (`0.155` = 15.5%); absent types deal no
damage after conversion.

***

### features

> `readonly` **features**: readonly [`BlueprintFeature`](../wiki/ships.Interface.BlueprintFeature)[]

Defined in: [src/ships/engineering.ts:117](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/ships/engineering.ts#L117)

The stat modifiers this grade applies (feed to [computeModifiers](../wiki/ships.Function.computeModifiers)).
