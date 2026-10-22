[@elite-dangerous-almanac/core](../wiki/modules) / [astro/nebulae-all](../wiki/astro.nebulae-all) / ALL\_NEBULAE

# Variable: ALL\_NEBULAE

> `const` **ALL\_NEBULAE**: readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

Defined in: [src/astro/nebulae-all.ts:38](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/7adb32a67bd0adba2edd10f613f91110139b26b7/typescript/src/astro/nebulae-all.ts#L38)

Every catalogued nebula — the concatenation of `REAL_NEBULAE`,
`PLANETARY_NEBULAE` and `PROCGEN_NEBULAE`, in that order (each class sorted by
name).

## Remarks

Filter on [Nebula.type](../wiki/astro.Interface.Nebula#type) to narrow it down after the fact.

## Example

```ts
import { ALL_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-all';

ALL_NEBULAE.find((n) => n.name === 'Horsehead Nebula')?.type;    // -> 'real'
ALL_NEBULAE.find((n) => n.name === 'Agnairt AA-A h36')?.type;     // -> 'procgen'
```
