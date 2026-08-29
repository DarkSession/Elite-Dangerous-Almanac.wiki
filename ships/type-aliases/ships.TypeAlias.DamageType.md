[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / DamageType

# Type Alias: DamageType

> **DamageType** = keyof [`DamageTypeValues`](../wiki/ships.Interface.DamageTypeValues)

Defined in: [src/ships/resistances.ts:106](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/f59adabf25926ccb9e1c8cb9ceae8edad456bea8/typescript/src/ships/resistances.ts#L106)

One of the four damage types a [DamageTypeValues](../wiki/ships.Interface.DamageTypeValues) carries a figure for.

## Remarks

This is the **defensive** set — what a shield or a hull resists. Absolute damage is
absent because nothing resists it. A weapon's *output* is broken down over a different
set, [DamageDistribution](../wiki/ships.Interface.DamageDistribution) in `./modules`, which carries `absolute` and `antiXeno`
and no `caustic`; the two are not interchangeable.
