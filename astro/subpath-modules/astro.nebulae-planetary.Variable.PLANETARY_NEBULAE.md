[@elite-dangerous-almanac/core](../wiki/modules) / [astro/nebulae-planetary](../wiki/astro.nebulae-planetary) / PLANETARY\_NEBULAE

# Variable: PLANETARY\_NEBULAE

> `const` **PLANETARY\_NEBULAE**: readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

Defined in: [src/astro/nebulae-planetary.ts:36](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/astro/nebulae-planetary.ts#L36)

All 5489 planetary nebulae, sorted by name.

## Remarks

Every record has `type: 'planetary'`. `name` is normally identical to `system`;
where explorers have given one a community name it is appended in parentheses
(`"Aemonz WZ-Y e6771 (Lazurite Nebula)"`).

## Example

```ts
import { PLANETARY_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-planetary';

PLANETARY_NEBULAE.length;  // -> 5489
PLANETARY_NEBULAE[0]?.name; // -> 'Aemonz EQ-Y e1899'
```
