[@elite-dangerous-almanac/core](../wiki/modules) / [astro/nebulae-all](../wiki/astro.nebulae-all) / ALL\_NEBULAE

# Variable: ALL\_NEBULAE

> `const` **ALL\_NEBULAE**: readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

Defined in: [src/astro/nebulae-all.ts:40](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/d9bca68ab3ef2bbb58feb7ba32dce0ff566f2c93/typescript/src/astro/nebulae-all.ts#L40)

Every catalogued nebula — the concatenation of `REAL_NEBULAE`,
`PLANETARY_NEBULAE` and `PROCGEN_NEBULAE`, in that order (each class sorted by
name).

## Remarks

Filter on [Nebula.type](../wiki/astro.Interface.Nebula#type) to narrow it down after the fact — though importing
the single catalogue you need is cheaper, since it keeps the others out of your
bundle entirely.

## Example

```ts
import { ALL_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-all';

ALL_NEBULAE.find((n) => n.name === 'Horsehead Nebula')?.type;    // -> 'real'
ALL_NEBULAE.find((n) => n.name === 'Agnairt AA-A h36')?.type;     // -> 'procgen'
```
