[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / PERMIT\_LOCKED\_REGIONS

# Variable: PERMIT\_LOCKED\_REGIONS

> `const` **PERMIT\_LOCKED\_REGIONS**: readonly `string`[]

Defined in: [src/astro/permit-locked-regions.ts:27](https://github.com/DarkSession/Elite-Dangerous-Almanac/blob/a23c4d4c7ad5888f73e07352036d2acb8948a75e/typescript/src/astro/permit-locked-regions.ts#L27)

The 28 permit-locked regions, sorted by name.

## Remarks

Each entry is both a hand-authored region name and the whole-token prefix used
by system names inside it. The array is frozen at runtime.

## Example

```ts
import { PERMIT_LOCKED_REGIONS } from '@elite-dangerous-almanac/core/astro/permit-locked-regions';

PERMIT_LOCKED_REGIONS.slice(0, 3); // -> [ 'Bleia1', 'Bleia2', 'Bleia3' ]
```
