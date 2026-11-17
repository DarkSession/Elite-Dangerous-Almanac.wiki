[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / PERMIT\_LOCKED\_SYSTEMS

# Variable: PERMIT\_LOCKED\_SYSTEMS

> `const` **PERMIT\_LOCKED\_SYSTEMS**: readonly [`PermitLockedSystem`](../wiki/astro.Interface.PermitLockedSystem)[]

Defined in: [src/astro/permit-locked-systems.ts:52](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/be5678fa767926bbae72af32e534fed4664c8dd4/typescript/src/astro/permit-locked-systems.ts#L52)

The individually permit-locked systems, sorted by name.

## Remarks

The array and every record are frozen at runtime. Region-locked systems are not
listed here; see `PERMIT_LOCKED_REGIONS` in `./permit-locked-regions`.

## Example

```ts
import { PERMIT_LOCKED_SYSTEMS } from '@elite-dangerous-almanac/core/astro/permit-locked-systems';

PERMIT_LOCKED_SYSTEMS.find((system) => system.name === 'Sol')?.id64;
// -> 10477373803n
```
