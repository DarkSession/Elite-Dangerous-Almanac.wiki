[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ModuleLimitGroup

# Type Alias: ModuleLimitGroup

> **ModuleLimitGroup** = `"experimentalWeapon"`

Defined in: [src/ships/modules.ts:133](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/ships/modules.ts#L133)

A game-enforced per-ship module-count family.

## Remarks

Unlike [ModuleExclusionGroup](../wiki/ships.TypeAlias.ModuleExclusionGroup), a limit group may allow more than one fitted
module and another module may raise its allowance. The only current family is the
experimental-weapon limit shared by AX and Guardian weapons.
