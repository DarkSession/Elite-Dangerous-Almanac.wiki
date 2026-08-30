[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / REAL\_NEBULAE

# Variable: REAL\_NEBULAE

> `const` **REAL\_NEBULAE**: readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

Defined in: [src/astro/nebulae-real.ts:36](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/astro/nebulae-real.ts#L36)

All 180 real-world nebulae and dark regions, sorted by name.

## Remarks

Every record has `type: 'real'`. Search it with `nearestNebulae` or
`nebulaeWithin` from `./nebulae`.

## Example

```ts
import { REAL_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-real';

REAL_NEBULAE.length; // -> 180
REAL_NEBULAE.find((n) => n.name === 'Horsehead Nebula')?.system;
// -> 'Horsehead Dark Region IR-V c2-9'
```
