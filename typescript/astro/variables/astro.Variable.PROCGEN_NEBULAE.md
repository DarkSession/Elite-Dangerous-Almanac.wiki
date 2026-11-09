[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / PROCGEN\_NEBULAE

# Variable: PROCGEN\_NEBULAE

> `const` **PROCGEN\_NEBULAE**: readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

Defined in: [src/astro/nebulae-procgen.ts:35](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/900896230665b4dfd6738bdfe87eff066bfc5cb3/typescript/src/astro/nebulae-procgen.ts#L35)

Every procedurally generated nebula, sorted by name.

## Remarks

Every record has `type: 'procgen'`. Note that `name` and `system` differ here:
the nebula is named for its own boxel (`Agnairt AA-A h36`) while `system` is the
catalogued system nearby (`Agnairt TA-U d4-360`).

## Example

```ts
import { PROCGEN_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-procgen';

PROCGEN_NEBULAE[0]?.name;   // -> 'Agnairt AA-A h36'
PROCGEN_NEBULAE[0]?.system; // -> 'Agnairt TA-U d4-360'
```
