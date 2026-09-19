[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleLimitGroup

# Type Alias: ModuleLimitGroup

> **ModuleLimitGroup** = `"experimentalWeapon"`

Defined in: [src/ships/modules.ts:133](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/988a6011347c49cb89a0a42ffe9d9db1ef457adc/typescript/src/ships/modules.ts#L133)

A game-enforced per-ship module-count family.

## Remarks

Unlike [ModuleExclusionGroup](../wiki/ships.TypeAlias.ModuleExclusionGroup), a limit group may allow more than one fitted
module and another module may raise its allowance. The only current family is the
experimental-weapon limit shared by AX and Guardian weapons.
