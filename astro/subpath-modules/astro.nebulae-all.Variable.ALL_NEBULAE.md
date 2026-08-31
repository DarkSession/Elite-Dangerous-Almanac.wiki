[@elite-dangerous-almanac/core](../wiki/modules) / [astro/nebulae-all](../wiki/astro.nebulae-all) / ALL\_NEBULAE

# Variable: ALL\_NEBULAE

> `const` **ALL\_NEBULAE**: readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

Defined in: [src/astro/nebulae-all.ts:40](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/6bfb9f530ceaf5a8e4c518c34e5a2057e781260f/typescript/src/astro/nebulae-all.ts#L40)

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

ALL_NEBULAE.length;                                        // -> 5835
ALL_NEBULAE.filter((n) => n.type === 'procgen').length;    // -> 166
```
