[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / GalacticPosition

# Interface: GalacticPosition

Defined in: [src/astro/galactic-position.ts:22](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/astro/galactic-position.ts#L22)

A point in the galaxy, in light-years, with Sol at the origin.

## Example

```ts
import type { GalacticPosition } from '@elite-dangerous-almanac/core/astro';

const position: GalacticPosition = { x: 751, y: -179, z: -91 };
```

## Properties

### x

> `readonly` **x**: `number`

Defined in: [src/astro/galactic-position.ts:24](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/astro/galactic-position.ts#L24)

Galactic X in light-years (Sol at origin).

***

### y

> `readonly` **y**: `number`

Defined in: [src/astro/galactic-position.ts:26](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/astro/galactic-position.ts#L26)

Galactic Y in light-years (Sol at origin).

***

### z

> `readonly` **z**: `number`

Defined in: [src/astro/galactic-position.ts:28](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/f41cd4359cecd9f1d5d5766721e20e887929b6e4/typescript/src/astro/galactic-position.ts#L28)

Galactic Z in light-years (Sol at origin).
