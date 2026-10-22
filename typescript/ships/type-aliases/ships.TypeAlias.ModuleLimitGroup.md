[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleLimitGroup

# Type Alias: ModuleLimitGroup

> **ModuleLimitGroup** = `"experimentalWeapon"`

Defined in: [src/ships/modules.ts:133](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/587767eaf693734bba47cc8b6908382e63c19d73/typescript/src/ships/modules.ts#L133)

A game-enforced per-ship module-count family.

## Remarks

Unlike [ModuleExclusionGroup](../wiki/ships.TypeAlias.ModuleExclusionGroup), a limit group may allow more than one fitted
module and another module may raise its allowance. The only current family is the
experimental-weapon limit shared by AX and Guardian weapons.
