[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleLimitEntry

# Interface: ModuleLimitEntry

Defined in: [src/ships/module-limits.ts:34](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/2eb584a5d7277eefab1452d550314f5721db5f55/typescript/src/ships/module-limits.ts#L34)

The limit metadata needed by [calculateModuleLimits](../wiki/ships.Function.calculateModuleLimits).

## Properties

### limitGroup?

> `readonly` `optional` **limitGroup?**: `"experimentalWeapon"`

Defined in: [src/ships/module-limits.ts:36](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/2eb584a5d7277eefab1452d550314f5721db5f55/typescript/src/ships/module-limits.ts#L36)

Per-ship count family this fitted module consumes, if any.

***

### limitIncrease?

> `readonly` `optional` **limitIncrease?**: [`ModuleLimitIncrease`](../wiki/ships.Interface.ModuleLimitIncrease)

Defined in: [src/ships/module-limits.ts:38](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/2eb584a5d7277eefab1452d550314f5721db5f55/typescript/src/ships/module-limits.ts#L38)

Allowance increase this fitted module grants, if any.
