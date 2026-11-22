[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / REAL\_NEBULAE

# Variable: REAL\_NEBULAE

> `const` **REAL\_NEBULAE**: readonly [`Nebula`](../wiki/astro.Interface.Nebula)[]

Defined in: [src/astro/nebulae-real.ts:36](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/nebulae-real.ts#L36)

Every real-world nebula and dark region, sorted by name.

## Remarks

Every record has `type: 'real'`. Search it with `nearestNebulae` or
`nebulaeWithin` from `./nebulae`.

## Example

```ts
import { REAL_NEBULAE } from '@elite-dangerous-almanac/core/astro/nebulae-real';

REAL_NEBULAE[0]?.name; // -> 'Aquila Dark Region'
REAL_NEBULAE.find((n) => n.name === 'Horsehead Nebula')?.system;
// -> 'Horsehead Dark Region IR-V c2-9'
```
