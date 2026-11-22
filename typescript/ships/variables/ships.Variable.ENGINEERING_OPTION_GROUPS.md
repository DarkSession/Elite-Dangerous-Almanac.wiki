[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ENGINEERING\_OPTION\_GROUPS

# Variable: ENGINEERING\_OPTION\_GROUPS

> `const` **ENGINEERING\_OPTION\_GROUPS**: `Readonly`\<`Record`\<[`EngineeringGroupId`](../wiki/ships.TypeAlias.EngineeringGroupId), [`EngineeringOptionGroup`](../wiki/ships.Interface.EngineeringOptionGroup)\>\> = `DATA.groups`

Defined in: [src/ships/engineering-options.ts:169](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/ships/engineering-options.ts#L169)

Every module group that can be engineered, keyed by a stable group id
(e.g. `"beamLasers"`, `"powerDistributors"`).

## Example

```ts
import { ENGINEERING_OPTION_GROUPS } from '@elite-dangerous-almanac/core/ships/engineering-options';

ENGINEERING_OPTION_GROUPS['beamLasers'].blueprints.includes('Weapon_Efficient'); // -> true
```
