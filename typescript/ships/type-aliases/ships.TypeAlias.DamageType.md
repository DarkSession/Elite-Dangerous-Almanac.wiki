[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageType

# Type Alias: DamageType

> **DamageType** = keyof [`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

Defined in: [src/ships/resistances.ts:107](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/ships/resistances.ts#L107)

One of the four damage types a [DamageTypeValues](../wiki/ships.Interface.DamageTypeValues) carries a figure for.

## Remarks

This is the **defensive** set — what a shield or a hull resists. Absolute damage is
absent because nothing resists it. A weapon's *output* is broken down over a different
set, [DamageDistribution](../wiki/ships.Interface.DamageDistribution) in `./modules`, which shares these four names but also
carries `absolute`, `antiXeno` and `unclassified` shares; the two are not
interchangeable.
