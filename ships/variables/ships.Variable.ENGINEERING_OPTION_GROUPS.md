[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ENGINEERING\_OPTION\_GROUPS

# Variable: ENGINEERING\_OPTION\_GROUPS

> `const` **ENGINEERING\_OPTION\_GROUPS**: `Readonly`\<`Record`\<[`EngineeringGroupId`](../wiki/ships.TypeAlias.EngineeringGroupId), [`EngineeringOptionGroup`](../wiki/ships.Interface.EngineeringOptionGroup)\>\> = `DATA.groups`

Defined in: [src/ships/engineering-options.ts:173](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6bfb9f530ceaf5a8e4c518c34e5a2057e781260f/typescript/src/ships/engineering-options.ts#L173)

Every module group that can be engineered, keyed by a stable group id
(e.g. `"beamLasers"`, `"powerDistributors"`).

## Example

```ts
import { ENGINEERING_OPTION_GROUPS } from '@elite-dangerous-almanac/core/ships/engineering-options';

ENGINEERING_OPTION_GROUPS['beamLasers'].experimentals.length; // -> 9
ENGINEERING_OPTION_GROUPS['beamLasers'].blueprints.length; // -> 7
```
