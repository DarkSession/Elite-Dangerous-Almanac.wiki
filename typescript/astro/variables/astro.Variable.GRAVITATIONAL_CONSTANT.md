[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / GRAVITATIONAL\_CONSTANT

# Variable: GRAVITATIONAL\_CONSTANT

> `const` **GRAVITATIONAL\_CONSTANT**: `6.6743e-11` = `6.6743e-11`

Defined in: [src/astro/body-physics.ts:44](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/5e8ac31e9d3f40df18570584b411b6cf86c24fdd/typescript/src/astro/body-physics.ts#L44)

Newton's gravitational constant, in m³ kg⁻¹ s⁻² (CODATA).

## Remarks

Exported because every orbital figure this library reports is proportional to it, so a
consumer reproducing one gets the same answer rather than a near miss.
