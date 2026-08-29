[@elite-dangerous-almanac/core](../wiki/modules) / [ships](../wiki/ships) / ENGINEERING\_OPTION\_GROUPS

# Variable: ENGINEERING\_OPTION\_GROUPS

> `const` **ENGINEERING\_OPTION\_GROUPS**: `Readonly`\<`Record`\<[`EngineeringGroupId`](../wiki/ships.TypeAlias.EngineeringGroupId), [`EngineeringOptionGroup`](../wiki/ships.Interface.EngineeringOptionGroup)\>\> = `DATA.groups`

Defined in: [src/ships/engineering-options.ts:167](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/abc72da740b97eabc33e5ef89b14780a642729df/typescript/src/ships/engineering-options.ts#L167)

Every module group that can be engineered, keyed by a stable group id
(e.g. `"beamLasers"`, `"powerDistributors"`).

## Example

```ts
import { ENGINEERING_OPTION_GROUPS } from '@elite-dangerous-almanac/core/ships/engineering-options';

ENGINEERING_OPTION_GROUPS['beamLasers'].name; // -> 'Beam Lasers'
ENGINEERING_OPTION_GROUPS['beamLasers'].experimentals.length; // -> 9
```
