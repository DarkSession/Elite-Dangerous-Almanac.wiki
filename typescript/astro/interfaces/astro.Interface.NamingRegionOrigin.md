[@elite-dangerous-almanac/core](../wiki/modules) / [astro](../wiki/astro) / NamingRegionOrigin

# Interface: NamingRegionOrigin

Defined in: [src/astro/naming-region-origins.ts:47](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/naming-region-origins.ts#L47)

A region's origin and extent, in internal units (32 per light-year, measured
from the galaxy corner).

## Example

```ts
import type { NamingRegionOrigin } from '@elite-dangerous-almanac/core/astro/naming-region-origins';

const origin: NamingRegionOrigin = {
  name: 'Example Sector',
  x0: 0, y0: 0, z0: 0,
  sizeX: 40960, sizeY: 40960, sizeZ: 40960,
};
```

## Properties

### name

> `readonly` **name**: `string`

Defined in: [src/astro/naming-region-origins.ts:49](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/naming-region-origins.ts#L49)

The region name, as catalogued.

***

### sizeX

> `readonly` **sizeX**: `number`

Defined in: [src/astro/naming-region-origins.ts:57](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/naming-region-origins.ts#L57)

Extent along X in internal units.

***

### sizeY

> `readonly` **sizeY**: `number`

Defined in: [src/astro/naming-region-origins.ts:59](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/naming-region-origins.ts#L59)

Extent along Y in internal units.

***

### sizeZ

> `readonly` **sizeZ**: `number`

Defined in: [src/astro/naming-region-origins.ts:61](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/naming-region-origins.ts#L61)

Extent along Z in internal units.

***

### x0

> `readonly` **x0**: `number`

Defined in: [src/astro/naming-region-origins.ts:51](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/naming-region-origins.ts#L51)

Origin X in internal units.

***

### y0

> `readonly` **y0**: `number`

Defined in: [src/astro/naming-region-origins.ts:53](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/naming-region-origins.ts#L53)

Origin Y in internal units.

***

### z0

> `readonly` **z0**: `number`

Defined in: [src/astro/naming-region-origins.ts:55](https://github.com/Elite-Dangerous-Almanac/Almanac-Core/blob/74a55c40731efe1b2b1061273d09df641d6311dc/typescript/src/astro/naming-region-origins.ts#L55)

Origin Z in internal units.
