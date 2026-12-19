[@elite-dangerous-almanac/core](../wiki/modules) / [astro/nebulae-planetary](../wiki/astro.nebulae-planetary) / PLANETARY\_NEBULAE

# Variable: PLANETARY\_NEBULAE

> `const` **PLANETARY\_NEBULAE**: readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

Defined in: [src/astro/nebulae-planetary.ts:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/afcac1cfc9fd9e390519184af7bf3fd14207bddc/typescript/src/astro/nebulae-planetary.ts#L35)

Every planetary nebula, sorted by name.

## Remarks

Every record has `type: 'planetary'`. `name` is normally identical to `system`;
where explorers have given one a community name it is appended in parentheses
(`"Aemonz WZ-Y e6771 (Lazurite Nebula)"`).

## Example

```ts
import { PLANETARY_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-planetary';

PLANETARY_NEBULAE[0]?.name; // -> 'Aemonz EQ-Y e1899'
```
