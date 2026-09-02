[@elite-dangerous-almanac/core](../wiki/modules) / [equipment](../wiki/equipment) / PersonalModifier

# Interface: PersonalModifier

Defined in: [src/equipment/engineering.ts:56](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/engineering.ts#L56)

One stat multiplier an engineer-applied modification puts on a suit or a handheld
weapon.

## Remarks

A personal modification is applied in one step: it has no grade and no quality roll,
so a modifier is a single factor rather than the `[min, max]` band a ship blueprint
feature carries. `1` is the no-op value and is never stored — a recipe lists only the
stats it actually moves.

## Properties

### multiplier

> `readonly` **multiplier**: `number`

Defined in: [src/equipment/engineering.ts:69](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/engineering.ts#L69)

The factor the stat is multiplied by, e.g. `1.5` for a 50% increase.

***

### roundUp?

> `readonly` `optional` **roundUp?**: `boolean`

Defined in: [src/equipment/engineering.ts:71](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/engineering.ts#L71)

Whether the game rounds the result up to a whole number, as it does a magazine.

***

### stat

> `readonly` **stat**: `string`

Defined in: [src/equipment/engineering.ts:67](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/9493b9e0d43e38d8bc6bf258d3484340e9fed240/typescript/src/equipment/engineering.ts#L67)

The stat the factor multiplies, named as the equipment catalogues name it —
`"magazineSize"`, `"effectiveRange"`, `"batteryCapacity"`, `"goodsCapacity"`.

#### Remarks

Six stats the game shows on foot have no catalogue field, because the panel shows
no base for them, and are named for what they are: `"meleeDamage"`,
`"sprintDuration"`, `"toolEnergyDrain"`, `"reloadSpeed"`, and the pressurised and
unpressurised firing audible ranges.
