[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / BlueprintFeature

# Interface: BlueprintFeature

Defined in: [src/ships/engineering.ts:68](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/abc72da740b97eabc33e5ef89b14780a642729df/typescript/src/ships/engineering.ts#L68)

One stat a blueprint grade modifies, bounded by the quality roll.

## Properties

### label

> `readonly` **label**: `string`

Defined in: [src/ships/engineering.ts:80](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/abc72da740b97eabc33e5ef89b14780a642729df/typescript/src/ships/engineering.ts#L80)

The Modifier Label the stat is known by, e.g. `"FSDOptimalMass"`, `"Mass"`.

#### Remarks

These are the journal's own labels, with one deliberate exception: the recipes
that shorten a weapon's fire interval carry `"BurstInterval"`, the stat they
change, where a journal reports the resulting `"RateOfFire"` instead. See
[`data/ships/SOURCES.md`](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/main/data/ships/SOURCES.md).
`"GuardianModuleResistance"` is the other non-scalar case: it grants the
`guardianZoneResistance` capability, and its displayed bounds are not arithmetic.

***

### max

> `readonly` **max**: `number`

Defined in: [src/ships/engineering.ts:86](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/abc72da740b97eabc33e5ef89b14780a642729df/typescript/src/ships/engineering.ts#L86)

Modifier value at quality `1` (the best roll).

***

### method

> `readonly` **method**: [`ModifierMethod`](../wiki/ships.TypeAlias.ModifierMethod)

Defined in: [src/ships/engineering.ts:82](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/abc72da740b97eabc33e5ef89b14780a642729df/typescript/src/ships/engineering.ts#L82)

How the value applies.

***

### min

> `readonly` **min**: `number`

Defined in: [src/ships/engineering.ts:84](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/abc72da740b97eabc33e5ef89b14780a642729df/typescript/src/ships/engineering.ts#L84)

Modifier value at quality `0` (the worst roll).
