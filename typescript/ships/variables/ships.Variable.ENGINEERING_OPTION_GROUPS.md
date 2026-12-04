[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ENGINEERING\_OPTION\_GROUPS

# Variable: ENGINEERING\_OPTION\_GROUPS

> `const` **ENGINEERING\_OPTION\_GROUPS**: `Readonly`\<`Record`\<[`EngineeringGroupId`](../wiki/ships.TypeAlias.EngineeringGroupId), [`EngineeringOptionGroup`](../wiki/ships.Interface.EngineeringOptionGroup)\>\> = `DATA.groups`

Defined in: [src/ships/engineering-options.ts:169](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/4bf16d259662847c8857498ed17b9d27a2d67997/typescript/src/ships/engineering-options.ts#L169)

Every module group that can be engineered, keyed by a stable group id
(e.g. `"beamLasers"`, `"powerDistributors"`).

## Example

```ts
import { ENGINEERING_OPTION_GROUPS } from '@elite-dangerous-almanac/core/ships/engineering-options';

ENGINEERING_OPTION_GROUPS['beamLasers'].blueprints.includes('Weapon_Efficient'); // -> true
```
