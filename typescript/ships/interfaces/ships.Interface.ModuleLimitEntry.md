[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleLimitEntry

# Interface: ModuleLimitEntry

Defined in: [src/ships/module-limits.ts:34](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/module-limits.ts#L34)

The limit metadata needed by [calculateModuleLimits](../wiki/ships.Function.calculateModuleLimits).

## Properties

### limitGroup?

> `readonly` `optional` **limitGroup?**: `"experimentalWeapon"`

Defined in: [src/ships/module-limits.ts:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/module-limits.ts#L36)

Per-ship count family this fitted module consumes, if any.

***

### limitIncrease?

> `readonly` `optional` **limitIncrease?**: [`ModuleLimitIncrease`](../wiki/ships.Interface.ModuleLimitIncrease)

Defined in: [src/ships/module-limits.ts:38](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/ships/module-limits.ts#L38)

Allowance increase this fitted module grants, if any.
